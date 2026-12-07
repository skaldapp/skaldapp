<template lang="pug">
Milkdown(@click.capture="navigate")
</template>

<script setup lang="ts">
import type { Handle } from "mdast-util-to-markdown";

import { Crepe } from "@milkdown/crepe";
import darkTheme from "@milkdown/crepe/theme/frame-dark.css?inline";
import lightTheme from "@milkdown/crepe/theme/frame.css?inline";
import { remarkStringifyOptionsCtx } from "@milkdown/kit/core";
import { htmlAttr, htmlSchema } from "@milkdown/kit/preset/commonmark";
import { replaceAll } from "@milkdown/utils";
import { Milkdown, useEditor } from "@milkdown/vue";
import {
  apiKeySlice,
  baseURLSlice,
  copilotPlugin,
  endpointSlice,
  filenameSlice,
  modelSlice,
} from "@skaldapp/milkdown-copilot";
import { sharedStore } from "@skaldapp/shared";
import { useStyleTag } from "@vueuse/core";
import { split } from "hexo-front-matter";
import { storeToRefs } from "pinia";
import { highlight, languages } from "prismjs";
import { useQuasar } from "quasar";
import { onUnmounted, toRefs, watch } from "vue";
import { useI18n } from "vue-i18n";

import { useDataStore } from "@/stores/data";
import { cancel, deep, immediate, persistent } from "@/stores/defaults";
import { useIoStore } from "@/stores/io";
import { useMainStore } from "@/stores/main";

const $q = useQuasar(),
  blockCaptionPlaceholderText = "Write Image Title",
  dataStore = useDataStore(),
  link: Handle = (node, parent, state, info) =>
    ((text) =>
      text === node.url ? node.url : `[${text}](${node.url as string})`)(
      state.containerPhrasing(node, info),
    ),
  text: Handle = ({ value }) =>
    value.replace(/\*/g, "\\*").replace(/`/g, "\\`"),
  handlers = { link, text },
  ioStore = useIoStore(),
  mainStore = useMainStore(),
  urls = new Map(),
  yaml = "---",
  { css } = useStyleTag($q.dark.isActive ? darkTheme : lightTheme),
  { getModel } = dataStore,
  { getObjectBlob, headObject, putObject } = ioStore,
  { kvNodes, nodes } = toRefs(sharedStore),
  { openAI } = storeToRefs(mainStore),
  { selected } = storeToRefs(dataStore),
  { t } = useI18n();

let front = "",
  textModel = await getModel(selected.value);

const clearUrls = () => {
    [...urls.values()].forEach((url) => {
      URL.revokeObjectURL(url);
    });
    urls.clear();
  },
  onUpload = async (file: File) => {
    const { name, type } = file;
    const filePath = `uploads/${name}`,
      message = t("The file is already exist, do you want to replace it?"),
      title = t("Confirm");

    try {
      await headObject(filePath);
      await new Promise((resolve, reject) => {
        $q.dialog({ cancel, message, persistent, title })
          .onOk(() => {
            reject(new Error());
          })
          .onCancel(() => {
            resolve(undefined);
          });
      });
      urls.set(filePath, URL.createObjectURL(await getObjectBlob(filePath)));
    } catch {
      void putObject(filePath, new Uint8Array(await file.arrayBuffer()), type);
      urls.set(filePath, URL.createObjectURL(file));
    }
    return filePath;
  },
  proxyDomURL = async (url: string) => {
    if (!urls.has(url) && !URL.canParse(url)) {
      const image = await getObjectBlob(url);
      if (image.size) urls.set(url, URL.createObjectURL(image));
    }
    return urls.get(url) ?? url;
  },
  featureConfigs = {
    [Crepe.Feature.ImageBlock]: {
      blockCaptionPlaceholderText,
      onUpload,
      proxyDomURL,
    },
  },
  getValue = () => {
    const value = textModel.getValue(),
      { content, data, prefixSeparator, separator } = split(value);
    if (data && separator === yaml && prefixSeparator) {
      front = data;
      return content;
    } else {
      front = "";
      return value;
    }
  },
  navigate = (e: MouseEvent) => {
    const target = e.target as Element | null;
    if (target?.classList.contains("link-display")) {
      const href = target.getAttribute("href");
      if (href)
        try {
          new URL(href);
        } catch {
          e.preventDefault();
          const { pathname } = new URL(
              href,
              `http://localhost${kvNodes.value[selected.value]?.to ?? "/"}`,
            ),
            url = decodeURIComponent(
              pathname.endsWith("/") ? pathname : `${pathname}/`,
            ).replace(/ /g, "_"),
            { id } = nodes.value.find(({ to }) => to === url) ?? {};
          if (id) selected.value = id;
        }
    }
  },
  { get } = useEditor((root) => {
    const defaultValue = getValue(),
      crepe = new Crepe({ defaultValue, featureConfigs, root });

    crepe
      .on((api) => {
        api.markdownUpdated((ctx, markdown) => {
          textModel.setValue(
            front
              ? `${yaml}
${front}
${yaml}

${markdown}`
              : markdown,
          );
        });
      })
      .editor.config((ctx) => {
        ctx.set(apiKeySlice, openAI.value.apiKey ?? "");
        ctx.set(baseURLSlice, openAI.value.baseURL ?? "");
        ctx.set(endpointSlice, openAI.value.endpoint ?? "");
        ctx.set(modelSlice, openAI.value.model ?? "");
        ctx.set(filenameSlice, `${selected.value}.md`);
        ctx.set(remarkStringifyOptionsCtx, { handlers });
      })
      .use(
        htmlSchema.extendSchema((prev) => (ctx) => ({
          ...prev(ctx),
          toDOM: (node) => {
            const span = document.createElement("span");
            const attr = {
              ...ctx.get(htmlAttr.key)(node),
              class: "inline-block",
              "data-type": "html",
              "data-value": node.attrs.value,
            };
            if (languages.html)
              span.innerHTML = `<code class="language-html">${highlight(node.attrs.value, languages.html, "html")}</code>`;
            else span.textContent = node.attrs.value;
            return ["span", attr, span.firstElementChild];
          },
        })),
      )
      .use(copilotPlugin);

    return crepe;
  });

watch(selected, async (value) => {
  textModel = await getModel(value);
  clearUrls();
  get()?.action(replaceAll(getValue(), true));
  get()?.action((ctx) => {
    ctx.set(filenameSlice, `${value}.md`);
  });
});

watch(
  () => $q.dark.isActive,
  (value) => {
    css.value = value ? darkTheme : lightTheme;
  },
  { immediate },
);

watch(
  openAI,
  (value) => {
    get()?.action((ctx) => {
      ctx.set(apiKeySlice, value.apiKey ?? "");
      ctx.set(baseURLSlice, value.baseURL ?? "");
      ctx.set(endpointSlice, value.endpoint ?? "");
      ctx.set(modelSlice, value.model ?? "");
    });
  },
  { deep },
);

onUnmounted(clearUrls);
</script>

<style scoped lang="scss">
:deep(.milkdown) {
  height: 100%;
}
:deep(.milkdown) .ProseMirror {
  @media (max-width: $breakpoint-sm-max) {
    padding-right: 60px;
  }
}
</style>
