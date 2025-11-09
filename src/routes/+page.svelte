<script lang="ts">
  import {
    FingerprintIcon,
    FileBracesIcon,
    TvMinimalPlayIcon,
  } from "@lucide/svelte";
  import { Navigation } from "@skeletonlabs/skeleton-svelte";
  import { CrossTalkComments } from "crosstalk-comments-livechat-svelte";

  const pageID = "article-123.1";

  const links = [
    { label: "Comments ID", href: "/", icon: FingerprintIcon },
    { label: "Comments URL", href: "/comments_url", icon: FileBracesIcon },
    { label: "Video Player", href: "/live_tv", icon: TvMinimalPlayIcon },
  ];
  let anchorRail =
    "btn hover:preset-tonal aspect-square w-full max-w-[84px] flex flex-col items-center gap-0.5";
</script>

<div
  class="w-full h-[640px] grid grid-cols-[auto_1fr] border border-surface-200-800"
>
  <Navigation layout="rail">
    <Navigation.Content>
      <Navigation.Menu>
        {#each links as link (link)}
          {@const Icon = link.icon}
          <a href={link.href} class={anchorRail}>
            <Icon class="size-5" />
            <span class="text-xs">{link.label}</span>
          </a>
        {/each}
      </Navigation.Menu>
    </Navigation.Content>
    <Navigation.Footer>
      <a href="https://crosstalk.cc" class={anchorRail} title="crosstalk home"
        >crosstalk.cc</a
      >
    </Navigation.Footer>
  </Navigation>
  <div>
    <h1 style="margin: 10px">
      Imagine this is an article with the ID <code>{pageID}</code>
    </h1>
    <h2 style="margin: 10px">Some subtitle</h2>
    <div style="margin: 15px">
      <p>
        Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus
        ex sapien vitae pellentesque sem placerat. In id cursus mi pretium
        tellus duis convallis. Tempus leo eu aenean sed diam urna tempor.
        Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis
        massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper
        vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra
        inceptos himenaeos.
        <br />
        Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus
        ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus
        duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus
        fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada
        lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti
        sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.
      </p>
    </div>
    <CrossTalkComments
      wp="crosstalkDemo"
      theme="light"
      {pageID}
      style="width: 100%"
    />
  </div>
</div>
