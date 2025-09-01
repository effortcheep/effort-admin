<template>
  <main>
    <n-layout has-sider position="absolute">
      <n-layout-sider>
        sider
      </n-layout-sider>
      <n-layout>
        <n-layout-header>
          header
        </n-layout-header>
        <n-layout-content :native-scrollbar="false" position="absolute" style="top: 64px; bottom: 64px; height: calc(100vh - 128px);">
          <RouterView />
        </n-layout-content>
        <n-layout-footer position="absolute" style="bottom: 0px">
          <TheFooter />
        </n-layout-footer>
      </n-layout>
    </n-layout>
  </main>
</template>
