<script setup>
import {Editor, EditorContent, FloatingMenu} from "@tiptap/vue-3"
import StarterKit from "@tiptap/starter-kit"
import Placeholder from "@tiptap/extension-placeholder";
</script>

<template>

  <FloatingMenu :editor="editor" v-if="editor">
    <button @click="editor.chain().focus().toggleHeading({ level: 1 }).run()" :class="{ 'is-active': editor.isActive('heading', { level: 1 }) }">
      H1
    </button>
  </FloatingMenu>

  <EditorContent :editor="editor" />
</template>

<script>
export default
{
  data() {
    return {
      editor: null
    }
  },

  mounted()
  {
    this.editor = new Editor({
      extensions: [
        StarterKit,
        Placeholder.configure({
          placeholder: 'Write something …',
        })
      ]
    })
  },

  beforeUnmount()
  {
    this.editor.destroy();
  }
}
</script>

<style scoped lang="scss">
#editor
{
  width: 100%;
  height: 100%;
}

.tiptap {
  > * + * {
    margin-top: 0.75em;
  }

  .ProseMirror
  {
    outline: #00000000;
  }

  code {
    background-color: rgba(#616161, 0.1);
    color: #616161;
  }
}

.tiptap p.is-empty::before {
  color: #000;
  content: attr(data-placeholder);
  float: left;
  height: 0;
  pointer-events: none;
}

.content {
  padding: 1rem 0 0;

  h3 {
    margin: 1rem 0 0.5rem;
  }

  pre {
    border-radius: 5px;
    color: #333;
  }

  code {
    display: block;
    white-space: pre-wrap;
    font-size: 0.8rem;
    padding: 0.75rem 1rem;
    background-color:#e9ecef;
    color: #495057;
  }
}
</style>
