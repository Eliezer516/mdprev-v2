<script>
    import CodeMirror from "svelte-codemirror-editor";
    import { markdown } from "@codemirror/lang-markdown";
    import { oneDark } from "@codemirror/theme-one-dark";
    import { Tabs, Tab, TabList, TabPanel } from 'svelte-tabs';

    let value = "# hola mundo";
</script>

<main>
  <Tabs>
    <TabList>
      <Tab>One</Tab>
      <Tab>Two</Tab>
    </TabList>
   
    <TabPanel>
      <CodeMirror bind:value lang={markdown()} theme={oneDark} styles={{ "&": { height: "100%"}}}/>
    </TabPanel>
   
    <TabPanel>
      <div id="md-result"></div>
    </TabPanel>
  </Tabs>
</main>

<style>
  :global(.svelte-tabs ul.svelte-tabs__tab-list) {
    border: none;
    display: flex;
  }

  :global(.svelte-tabs li.svelte-tabs__tab) {
    padding: 5px 8px;
    border:none;
    outline: none;
  }

  :global(.svelte-tabs li.svelte-tabs__selected) {
    border: none;
    background: #4F81E5;
    color: white;
  }

  :global(.svelte-tabs div.svelte-tabs__tab-panel) {
    margin: 0;
  }
</style>