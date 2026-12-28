<template lang="pug">
Milkdown(@click.capture="navigate")
</template>

<script setup lang="ts">
import type { AIProviderConfigValue } from "@milkdown/crepe/feature/ai";
import type { Handle } from "mdast-util-to-markdown";

import { Crepe } from "@milkdown/crepe";
import { createOpenAIProvider } from "@milkdown/crepe/llm-providers/openai";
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
  dangerouslyAllowBrowser = true,
  dataStore = useDataStore(),
  link: Handle = (node, parent, state, info) =>
    ((text) =>
      text === node.url ? node.url : `[${text}](${node.url as string})`)(
      state.containerPhrasing(node, info),
    ),
  text: Handle = ({ value }) => value,
  handlers = { link, text },
  ioStore = useIoStore(),
  mainStore = useMainStore(),
  urls = new Map(),
  { css } = useStyleTag($q.dark.isActive ? darkTheme : lightTheme),
  { getModel } = dataStore,
  { getObjectBlob, headObject, putObject } = ioStore,
  { kvNodes, nodes } = toRefs(sharedStore),
  { openAI } = storeToRefs(mainStore),
  { selected } = storeToRefs(dataStore),
  { t } = useI18n();

let textModel = await getModel(selected.value);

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
  features = {
    [Crepe.Feature.AI]: true,
    [Crepe.Feature.Mermaid]: true,
    [Crepe.Feature.TopBar]: true,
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
  { get, loading } = useEditor((root) => {
    const defaultValue = textModel.getValue(),
      crepe = new Crepe({
        defaultValue,
        exclude: ["Footnote"],
        featureConfigs,
        features,
        root,
      });

    crepe
      .on((api) => {
        api.markdownUpdated((ctx, markdown) => {
          textModel.setValue(markdown);
        });
      })
      .editor.config((ctx) => {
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
  get()?.action(replaceAll(textModel.getValue(), true));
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
  [loading, openAI],
  ([isLoading, { apiKey, baseURL, endpoint, model }]) => {
    if (!isLoading)
      get()?.action((ctx) => {
        const provider =
          apiKey && model && baseURL
            ? createOpenAIProvider({
                apiKey,
                baseURL: baseURL.replace(/\/v1$/, ""),
                dangerouslyAllowBrowser,
                model,
              })
            : undefined;
        ctx.set(apiKeySlice, apiKey ?? "");
        ctx.set(baseURLSlice, baseURL ?? "");
        ctx.set(endpointSlice, endpoint ?? "");
        ctx.set(modelSlice, model ?? "");
        ctx.update<AIProviderConfigValue, "aiProviderConfig">(
          "aiProviderConfig",
          (prev) => ({ ...prev, provider }),
        );
      });
  },
  { deep, immediate },
);

onUnmounted(clearUrls);
</script>

<style scoped lang="scss">
:deep(.milkdown) {
  height: 100%;
  overflow-y: auto;
}
:deep(.milkdown) .milkdown-ai-diff-actions {
  bottom: 48px;
}
:deep(.milkdown) .ProseMirror {
  @media (max-width: $breakpoint-sm-max) {
    padding-right: 60px;
  }
}
</style>
