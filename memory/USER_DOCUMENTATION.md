# User documentation <!-- Metadata: type: Outline; created: 2022-02-26 08:27:46; reads: 947; read: 2026-10-18 18:53:06; revision: 947; modified: 2026-10-18 18:53:06; importance: 0/5; urgency: 0/5; -->
Table of contents:

* [Basics](#basics)
* [Knowledge manager](#knowledge-manager)
    * [Create Notebook](#create-notebook)
        * [Create Note](#create-note)
        * [Edit Note](#edit-note)
    * [Open Notebook](#open-notebook)
    * [Outliner](#outliner)
        * [Promote note](#promote-note)
        * [Demote note](#demote-note)
        * [Move to first](#move-to-first)
        * [Up](#up)
        * [Down](#down)
        * [Move to last](#move-to-last)
    * [Live Preview](#live-preview)
        * [View and Edit mode](#view-and-edit-mode)
* [Wingman](#wingman)
    * [LLM provider configuration](#llm-provider-configuration)
    * [Fix grammar](#fix-grammar)
    * [Translate](#translate)
    * [Rewrite](#rewrite)
    * [Complete text](#complete-text)
    * [ELI5: Explain like I'm 5](#eli5--explain-like-i-m-5)
* [Markdown editor](#markdown-editor)
    * [Open Markdown file](#open-markdown-file)
    * [Markdown markup](#markdown-markup)
    * [Markdown mapping](#markdown-mapping)
        * [Document ~ Notebook](#document---notebook)
        * [Section ~ Note](#section---note)
    * [Markdown format](#markdown-format)
        * [Text](#text)
        * [Keyboard keys](#keyboard-keys)
        * [Images](#images)
        * [Links](#links)
        * [Smarty pants](#smarty-pants)
        * [HR](#hr)
        * [List](#list)
        * [Tasks](#tasks)
        * [Blockquote](#blockquote)
        * [Tables](#tables)
        * [Source code with syntax highlighting](#source-code-with-syntax-highlighting)
        * [Math](#math)
            * [MathJax](#mathjax)
        * [Diagrams](#diagrams)
        * [Comments](#comments)
    * [Drag & Drop Images and Files](#drag---drop-images-and-files)
    * [Table of contents generator](#table-of-contents-generator)
    * [Link completion](#link-completion)
* [Markdown IDE](#markdown-ide)
    * [Open Markdown directory](#open-markdown-directory)
        * [Multiple documents](#multiple-documents)
    * [Stencils](#stencils)
    * [Refactoring](#refactoring)
        * [Note refactoring](#note-refactoring)
    * [Home notebook](#home-notebook)
* [Search](#search)
    * [Fulltext](#fulltext)
    * [Name](#name)
    * [Tag](#tag)
* [Thinking Notebook](#thinking-notebook)
    * [Learning](#learning)
        * [MindForger repository](#mindforger-repository)
    * [Metadata](#metadata)
        * [Tags](#tags)
        * [Read/write statistics](#read-write-statistics)
        * [Progress](#progress)
        * [Deadlines](#deadlines)
        * [Things and types](#things-and-types)
        * [Relationships](#relationships)
    * [Auto-linking](#auto-linking)
    * [TaYR: Think as you Read](#tayr--think-as-you-read)
    * [TaYW: Think as you Write](#tayw--think-as-you-write)
    * [TaYB: Think as you Browse](#tayb--think-as-you-browse)
    * [TaYS: Think as you Search](#tays--think-as-you-search)
    * [Knowledge graph navigator](#knowledge-graph-navigator)
    * [Scopes](#scopes)
        * [Time Scope](#time-scope)
        * [Tag Scope](#tag-scope)
    * [Recognize what matters](#recognize-what-matters)
        * [Named-entity recognition](#named-entity-recognition)
        * [Semantic search and domains](#semantic-search-and-domains)
    * [Forgetting](#forgetting)
        * [Limbo](#limbo)
* [Productivity](#productivity)
    * [Urgency and Importance](#urgency-and-importance)
        * [Eisenhower matrix](#eisenhower-matrix)
    * [Organizers: tag-based aspects](#organizers--tag-based-aspects)
        * [Eisenhower matrix on tags](#eisenhower-matrix-on-tags)
        * [Kanban on Tags](#kanban-on-tags)
* [Machine learning: NLP](#machine-learning--nlp)
    * [CSV export](#csv-export)
* [Coaching](#coaching)
    * [GROW model](#grow-model)
    * [SMARTER goals](#smarter-goals)
* [Tools](#tools)
    * [CLI](#cli)
* [Cheatsheets](#cheatsheets)
    * [Markdown cheatsheet](#markdown-cheatsheet)
    * [MathJax cheatsheet](#mathjax-cheatsheet)
* [Keyboard shortcuts](#keyboard-shortcuts)
    * [Linux keyboard shortcuts](#linux-keyboard-shortcuts)
    * [macOS keyboard shortcuts](#macos-keyboard-shortcuts)
    * [Windows keyboard shortcuts](#windows-keyboard-shortcuts)
* [Command line and man](#command-line-and-man)
* [Library](#library)
  
This document _briefly_ describes key MindForger features. Are you new to MindForger? Start with [Getting Started](GETTING_STARTED.md).


# Basics <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 56; read: 2024-02-16 16:17:01; revision: 7; modified: 2024-02-13 08:16:32; -->
![MindForger basics: Note, Notebook, workspace and Notebook shelves](GETTING_STARTED.basics.png)

MindForger uses the following terminology:

* A [Note](GETTING_STARTED.md#note) is like **a page** of a notepad.
* A [Notebook](GETTING_STARTED.md#notebook) is like **a notepad**, it is an outline of Notes.
* A [workspace](GETTING_STARTED.md#workspace) is like **the desktop** of your desk, it is where your Notebooks are.
* A [Notebook shelf](GETTING_STARTED.md#notebook-shelf) is like **a bookshelf**, it is where you organize Notebooks.

For more details see [Basics](GETTING_STARTED.md#basics) section in the [Getting Started](GETTING_STARTED.md) guide.


# Knowledge manager <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 114; read: 2024-02-16 16:17:02; revision: 10; modified: 2024-02-16 15:10:37; -->
MindForger is a **knowledge management tool** - software which helps you to organize, store and find your knowledge. With MindForger, you create and maintain a [workspace](GETTING_STARTED.md#workspace) of your thoughts, ideas, notes and any other information you want to keep.

You can categorize and structure your knowledge using [hierarchical outlines](#outliner), a [knowledge graph](#knowledge-graph-navigator) and [tags](#tags). You can also [link](#auto-linking) related [Notes](GETTING_STARTED.md#note), so that you can easily move from one to another.

When you need something, [search](#search) finds it by a word, by a name or by a tag.

Overall, MindForger assists you in **organizing**, **accessing**, and **maximizing** the value of your **knowledge**.


## Create Notebook <!-- Metadata: type: Note; created: 2024-02-13 07:57:40; reads: 48; read: 2024-02-16 16:17:02; revision: 5; modified: 2024-02-16 14:53:45; -->
Create a **new** [Notebook](GETTING_STARTED.md#notebook) as follows:

1. open menu `Notebook`
    - 💡 if the `Notebook` menu is disabled,
      then open the list of Notebooks (menu `View/Notebooks`) or Notebook shelves
      (menu `View/Notebook Shelves`)
1. choose the `New` menu item
1. the `New Notebook` dialog is opened:
    - type in the Notebook name
    - feel free to change Notebook options and tags
1. click <kbd>OK</kbd> to create the Notebook


### Create Note <!-- Metadata: type: Note; created: 2024-02-13 07:57:43; reads: 34; read: 2024-02-16 16:17:02; revision: 2; modified: 2024-02-16 14:12:17; -->
Create a **new** [Note](GETTING_STARTED.md#note) as follows:

1. open menu `Note`
    - 💡 if the `Note` menu is disabled,
      then open the [Notebook](GETTING_STARTED.md#notebook) to which you want to add the Note
1. choose the `New` menu item
1. the `New Note` dialog is opened:
    - type in the Note name
    - feel free to change Note options and tags
1. click <kbd>OK</kbd> to create the Note


### Edit Note <!-- Metadata: type: Note; created: 2024-02-13 08:19:27; reads: 36; read: 2024-02-16 16:17:02; revision: 2; modified: 2024-02-16 14:12:17; -->
When you are viewing a [Note](GETTING_STARTED.md#note), you can edit it using one of the options below:

* **Double click** the Note preview.
* Choose menu `Note/Edit`.
* Use the <kbd>Ctrl-e</kbd> keyboard shortcut (<kbd>⌘-e</kbd> on macOS).

Once you finish editing the [Note](GETTING_STARTED.md#note), you can save it and return to the preview using one of the options below:

* Click the <kbd>Save & Leave</kbd> button at the bottom of the editor.
* Use the <kbd>Alt-Left</kbd> keyboard shortcut (<kbd>⌘-d</kbd> on macOS).

💡 click <kbd>Cancel</kbd> or use <kbd>Ctrl-g</kbd> to leave the editor **without** saving.


## Open Notebook <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 91; read: 2024-02-16 16:17:02; revision: 15; modified: 2024-02-16 14:57:20; -->
**Open** a [Notebook](GETTING_STARTED.md#notebook) as follows:

1. open the list of Notebooks (menu `View/Notebooks`)
   or Notebook shelves (menu `View/Notebook Shelves`)
1. choose the Notebook you want to open
1. open the Notebook using one of the following options:
    * hit the <kbd>Enter</kbd> key
    * double-click the Notebook


## Outliner <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 83; read: 2024-02-16 16:17:02; revision: 6; modified: 2024-02-16 15:16:13; -->
[![v](https://img.youtube.com/vi/LUqavHfKhnc/0.jpg)](https://www.youtube.com/watch?v=LUqavHfKhnc)

<!-- add section on outliners history - emphasize that that historical text is not mandatory -->

An **outliner** helps you to outline and structure your ideas. Notes in a [Notebook](GETTING_STARTED.md#notebook) form a **hierarchy**, and outlining actions change it, which makes the Notebook easier to organize and navigate:

1. open a [Notebook](GETTING_STARTED.md#notebook)
1. choose a [Note](GETTING_STARTED.md#note) in the tree of Notes
1. open menu `Note`
1. choose one of the **outlining actions**:

| Action | The Note moves | Linux and Windows | macOS |
| --- | --- | --- | --- |
| `Promote` | one level **up** in the hierarchy | <kbd>Ctrl-Left</kbd> | <kbd>⌘-Left</kbd> |
| `Demote` | one level **down** in the hierarchy | <kbd>Ctrl-Right</kbd> | <kbd>⌘-Right</kbd> |
| `Move to First` | to **the first** position on its level | <kbd>Ctrl-Shift-Up</kbd> | <kbd>⌘-Shift-Up</kbd> |
| `Move Up` | one position **up** on its level | <kbd>Ctrl-Up</kbd> | <kbd>⌘-Up</kbd> |
| `Move Down` | one position **down** on its level | <kbd>Ctrl-Down</kbd> | <kbd>⌘-Down</kbd> |
| `Move to Last` | to **the last** position on its level | <kbd>Ctrl-Shift-Down</kbd> | <kbd>⌘-Shift-Down</kbd> |

A Note is always moved **along with its child Notes**.


### Promote note <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 59; read: 2024-02-16 16:17:03; revision: 4; modified: 2024-02-16 14:59:10; -->
**Promote** a Note - move it one level **up** in the hierarchy:

1. open a [Notebook](GETTING_STARTED.md#notebook)
1. choose a [Note](GETTING_STARTED.md#note) in the tree of Notes
1. open menu `Note/Promote`


### Demote note <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 57; read: 2024-02-16 16:17:03; revision: 3; modified: 2024-02-16 14:59:16; -->
**Demote** a Note - move it one level **down** in the hierarchy:

1. open a [Notebook](GETTING_STARTED.md#notebook)
1. choose a [Note](GETTING_STARTED.md#note) in the tree of Notes
1. open menu `Note/Demote`


### Move to first <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 62; read: 2024-02-16 16:17:03; revision: 5; modified: 2024-02-16 14:59:25; -->
Move a Note to **the first** position on its level:

1. open a [Notebook](GETTING_STARTED.md#notebook)
1. choose a [Note](GETTING_STARTED.md#note) in the tree of Notes
1. open menu `Note/Move to First`


### Up <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 63; read: 2024-02-16 16:17:03; revision: 4; modified: 2024-02-16 14:59:35; -->
Move a Note one position **up** on its level:

1. open a [Notebook](GETTING_STARTED.md#notebook)
1. choose a [Note](GETTING_STARTED.md#note) in the tree of Notes
1. open menu `Note/Move Up`


### Down <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 61; read: 2024-02-16 16:17:03; revision: 4; modified: 2024-02-16 14:59:43; -->
Move a Note one position **down** on its level:

1. open a [Notebook](GETTING_STARTED.md#notebook)
1. choose a [Note](GETTING_STARTED.md#note) in the tree of Notes
1. open menu `Note/Move Down`


### Move to last <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 56; read: 2024-02-16 16:17:03; revision: 4; modified: 2024-02-16 14:59:48; -->
Move a Note to **the last** position on its level:

1. open a [Notebook](GETTING_STARTED.md#notebook)
1. choose a [Note](GETTING_STARTED.md#note) in the tree of Notes
1. open menu `Note/Move to Last`


## Live Preview <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 67; read: 2024-02-16 16:17:03; revision: 5; modified: 2024-02-16 15:16:32; -->
[![v](https://img.youtube.com/vi/vRDZSAHkk9Y/0.jpg)](https://www.youtube.com/watch?v=vRDZSAHkk9Y)

Live preview shows how your text will look **while you write** it: the editor is on one side and the preview on the other. Switch it on and off while you are editing a Note:

* click the <kbd>Preview</kbd> button at the bottom of the editor
* or choose menu `Edit/Live Preview`
* or use the <kbd>Ctrl-Shift-p</kbd> keyboard shortcut (<kbd>⌘-Shift-p</kbd> on macOS)

MindForger remembers your choice.

💡 if you want to see **only** the Note you work on, choose menu `View/Hoist`.


### View and Edit mode <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 56; read: 2024-02-16 16:17:15; revision: 3; modified: 2024-02-10 23:28:19; -->
<!-- new screnshot w/ overlay comments -->

![Image](USER_DOCUMENTATION.click-to-edit.png)

If you want to **edit** a section, either **double-click** anywhere in the
rendered preview on the right, or choose:

* menu `Notebook/Edit` for the title section
* menu `Note/Edit` for any other section


# Wingman <!-- Metadata: type: Note; created: 2024-02-13 11:34:18; reads: 66; read: 2026-09-20 16:48:15; revision: 28; modified: 2024-02-16 15:31:17; -->
[![v](https://img.youtube.com/vi/eyLV5P_Bujs/0.jpg)](https://www.youtube.com/watch?v=eyLV5P_Bujs)

Wingman is MindForger's **private AI assistant**. It brings the power of
[large language models](https://en.wikipedia.org/wiki/Large_language_model) (LLM)
to your Notes and it **runs on your computer** - open-weight models like
gpt-oss, Llama, GLM or Qwen hosted by [ollama](https://ollama.com) never send a
single word of your Notes anywhere.

Why **local AI**:

* **Privacy** - your Notes, ideas and plans stay on your machine.
* **Offline** - Wingman works without an internet connection.
* **Free** - no account, API key, subscription or per-token bill.
* **Your choice** - pick a model which fits your hardware and your language.

Whether you need to write an **in-depth analysis**, draft a **blog post**, prepare
a **plan**, or simply **generate ideas**, Wingman can also:

* summarize
* [explain](#eli5--explain-like-i-m-5)
* [translate](#translate)
* [rewrite / reformulate](#rewrite)
* [fix grammar](#fix-grammar)
* [complete text](#complete-text)
* find tasks in a Notebook or Note
* suggest synonyms and antonyms

... and much more - ask it anything using your own prompt.

**Wingman in MindForger**:

* menu `Knowledge/Wingman LLM` (<kbd>Ctrl-/</kbd> on Linux and Windows) opens the Wingman chat
  window where you run predefined or your own prompts, e.g. on the text selected in the
  Note editor
* submenus `Wingman LLM` of the `Notebook`, `Note` and `Edit` menus run the most common prompts
  directly - `Summarize`, `Explain`, `Find Tasks`, `Find Grammar Errors`, `Translate to English`,
  `Fix Grammar`, `Finish Text` or `Rewrite Text` - and `More prompts...` offers the rest

**SOTA models**: MindForger can talk to remote state-of-the-art (SOTA) large language
models of the LLM cloud providers as well. Such models are **out of scope** of this
documentation - your text is sent to a 3rd party when you use them. The `Your data privacy`
indicator in the Wingman preferences tells you whether the selected LLM keeps your data on your
machine or shares it. Local AI is the recommended way to use Wingman.


## LLM provider configuration <!-- Metadata: type: Note; created: 2024-02-13 11:34:29; reads: 113; read: 2026-09-20 16:53:36; revision: 79; modified: 2026-09-20 16:53:36; -->
Wingman uses a local LLM provider (for privacy) or a remote LLM provider (for SOTA performance).

**Prepare** the local LLM provider:

1. **install ollama** from https://ollama.com for macOS and Windows
    - run `curl -fsSL https://ollama.com/install.sh | sh` on Linux
1. **download a model** e.g. `ollama pull llama3.2` - browse the
   [model library](https://ollama.com/library) for more (gpt-oss, Qwen, GLM, ...).
   Bigger models give better answers, but need more memory (RAM/GPU) and are slower - start with
   a small one and upgrade if your hardware allows
1. **check** that ollama is running and the model is installed: `ollama list`
   (ollama serves its API at `http://localhost:11434`)

**Configure** the local (or remote) LLM in MindForger:

1. **add** the LLM provider:
    1. open menu `Knowledge`
    1. choose `Preferences` menu item
    1. select `Wingman` tab in the configuration dialog
    1. click <kbd>Add LLM</kbd> and choose `ollama`
    1. keep the default `ollama Server URL` (`http://localhost:11434`) - change it only if ollama runs on
       another machine
    1. choose the `LLM Model` from the list (<kbd>Refresh</kbd> loads the models installed in ollama)
       or type its name
    1. click <kbd>Probe</kbd> to check the configuration and <kbd>Add</kbd> to save it
1. select the ollama model in the `Use LLM` drop-down of the `Wingman` tab and click <kbd>Test Connection</kbd>
   to make sure that MindForger can talk to it - `Your data privacy` of the selected LLM
   confirms that your data is **not** shared with any 3rd party
1. click <kbd>OK</kbd> to save the preferences

If something goes wrong:

* `Could not connect to the ollama server` - check that ollama is running (`ollama serve`)
  and that the URL is correct
* `No models found on ollama server` - install a model using `ollama pull`

Now open Wingman using <kbd>Ctrl-/</kbd> and enjoy your **private AI**.


## Fix grammar <!-- Metadata: type: Note; created: 2024-02-13 11:34:51; reads: 59; read: 2026-09-20 16:47:11; revision: 6; modified: 2024-02-16 13:52:16; -->
[![v](https://img.youtube.com/vi/QLX9CWzzEa8/0.jpg)](https://www.youtube.com/watch?v=QLX9CWzzEa8)

Wingman corrects grammar and spelling of your text:

1. [edit](#edit-note) a Note and select the text you want to fix
1. open menu `Edit/Wingman LLM/Fix Grammar`
1. read the answer
1. click <kbd>Replace</kbd> to use it instead of the selected text, or <kbd>Append</kbd> to add it after the text

If you only want to know **what** is wrong, view the Note and choose menu `Note/Wingman LLM/Find Grammar Errors`.

💡 Wingman can change the meaning of your text, so always read the answer before you use it.


## Translate <!-- Metadata: type: Note; created: 2024-02-14 21:23:34; reads: 45; read: 2026-09-20 16:47:10; revision: 8; modified: 2024-02-16 13:46:41; -->
[![v](https://img.youtube.com/vi/akesdLhWZ-I/0.jpg)](https://www.youtube.com/watch?v=akesdLhWZ-I)

Translate the Note you are **viewing** to English using menu `Note/Wingman LLM/Translate to English`.

Translate a part of the Note, or translate to **any other language**:

1. [edit](#edit-note) the Note and select the text
1. open Wingman using menu `Knowledge/Wingman LLM` (<kbd>Ctrl-/</kbd>)
1. write your own prompt, e.g. `Translate to Spanish: #TEXT` - Wingman replaces `#TEXT` with the selected text
1. click <kbd>Run Prompt</kbd>
1. click <kbd>Replace</kbd> or <kbd>Append</kbd> to use the answer

Try it with this text in Czech - it is about the inventor of soft contact lenses:

> Otto Wichterle byl světově proslulý český vědec a vynálezce, pracující zejména v oblasti makromolekulární organické chemie, mezi jejíž zakladatele patřil. Proslulý je především svými objevy a vynálezy, které vedly k zásadnímu zdokonalení a celosvětovému rozšíření měkkých kontaktních čoček. Tyto výsledky vycházely z jeho původní vědecké práce v oblasti hydrogelů. Wichterle se proslavil též objevem umělého polyamidového vlákna – silonu.


## Rewrite <!-- Metadata: type: Note; created: 2024-02-13 11:35:32; reads: 43; read: 2024-02-16 16:17:14; revision: 6; modified: 2024-02-16 13:47:33; -->
[![v](https://img.youtube.com/vi/eyLV5P_Bujs/0.jpg)](https://www.youtube.com/watch?v=eyLV5P_Bujs)

Wingman says the same in other words:

1. [edit](#edit-note) a Note and select the text you want to rewrite
1. open menu `Edit/Wingman LLM/Rewrite Text`
1. click <kbd>Replace</kbd> or <kbd>Append</kbd> to use the answer

To choose the **style**, open menu `Edit/Wingman LLM/More prompts...` and run one of the predefined prompts:

| Prompt | Use it for |
| --- | --- |
| `Rewrite formally` | an e-mail to your customer |
| `Rewrite in academic style` | a paper or a thesis |
| `Rewrite in a slang style` | a message to your friends |
| `Shorten` | text which is too long |


## Complete text <!-- Metadata: type: Note; created: 2024-02-13 11:35:36; reads: 40; read: 2024-02-16 16:17:13; revision: 5; modified: 2024-02-16 13:47:57; -->
[![v](https://img.youtube.com/vi/eyLV5P_Bujs/0.jpg)](https://www.youtube.com/watch?v=eyLV5P_Bujs)

Write the beginning, and let Wingman continue:

1. [edit](#edit-note) a Note, write the first sentence or two, and select them
1. open menu `Edit/Wingman LLM/Finish Text`
1. click <kbd>Append</kbd> to add the answer after your text

💡 the more you write, the better Wingman knows what you want to say.


## ELI5: Explain like I'm 5 <!-- Metadata: type: Note; created: 2024-02-13 11:36:24; reads: 36; read: 2024-02-16 16:17:13; revision: 4; modified: 2024-02-16 13:48:12; -->
[![v](https://img.youtube.com/vi/fln4XdnlR0A/0.jpg)](https://www.youtube.com/watch?v=fln4XdnlR0A)

Is there a word you do not understand? Ask Wingman to explain it in a simple way:

1. [edit](#edit-note) a Note, and select the text or place the cursor on the word
1. open menu `Edit/Wingman LLM/Explain`
1. read the answer, and click <kbd>Append</kbd> if you want to keep it in the Note

You can also explain the **name** of the Notebook you are viewing: choose menu `Notebook/Wingman LLM/Explain`.


# Markdown editor <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 41; read: 2024-02-16 16:17:12; revision: 1; modified: 2022-02-26 08:27:46; -->
MindForger can be used as a Markdown **editor**.

It allows you to easily write [Markdown](#markdown-markup)
documents in a text editor with
Markdown **syntax** highlighting and an HTML rendered **preview**.

MindForger terminology:

* A Markdown file is a **Notebook**.
* A Markdown document section (line with leading `#`) is a **Note**.

See how MindForger [represents](#markdown-mapping) a Markdown document.


## Open Markdown file <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 49; read: 2024-02-16 16:17:12; revision: 3; modified: 2024-02-16 15:22:45; -->
MindForger can be used to edit a **single** Markdown file. Choose menu `Knowledge/Open/Markdown File`, or
run MindForger from the command line:

```
$ mindforger analysis.md
```

If the given file exists, then it's opened for editing, otherwise a
new Markdown file with this name is **created** and opened.


## Markdown markup <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 48; read: 2024-02-16 16:17:12; revision: 2; modified: 2022-03-10 08:54:35; -->
<!-- ... Ink example with simplistic MD: title, 2 sections, funny -->

> **Markdown** is a lightweight markup language for creating formatted text using a plain-text editor. John Gruber created Markdown in 2004 as a markup language that is easy to read in its source code form. Markdown is widely used for blogging and instant messaging, and also used elsewhere in online forums, collaborative software, documentation pages, and readme files. -- based on [Wikipedia](https://en.wikipedia.org/wiki/Markdown)

You can write your Notes as **plain text** without any formatting in MindForger.

However, you **may** use [Markdown markup](https://daringfireball.net/projects/markdown/) to emphasize important parts of the text, make links, create lists, etc. MindForger also uses Markdown to store your Notes, which enables you to open them in any Markdown editor or tool.

You don't have to learn the [Markdown specification](https://spec.commonmark.org/) as the MindForger editor and the `Format` menu will help and guide you.


## Markdown mapping <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 50; read: 2024-02-16 16:17:12; revision: 2; modified: 2024-02-16 15:20:08; -->
In order to enable quick **navigation** and **refactoring**
of Markdown documents, MindForger shows Markdown documents (**Notebooks**)
as an **outline** of Markdown sections (**Notes**) allowing
you to efficiently choose/read/edit/refactor a particular section.

![Image](FAQS.outliner-rules.png)

Compare the **text view** of a Markdown document
and the **MindForger view** in the image above:

* The `INSTALLATION` Markdown document is opened in a text editor (Emacs) on the **left**.
* The same Markdown document is opened in MindForger on the **right**.

As you can see, MindForger represents the hierarchy of sections
(prefixed with `#`, or underlined with `=` or `-` in the Markdown syntax)
as a **tree** - called an **outline**:

* The tree of sections (on the left side of the MindForger window) reflects
  the **depth/level** of individual sections e.g. section `UBUNTU`
  on the second level is prefixed with `##` and shown on the second
  level in the tree.

![Image](FAQS.title-section-edit.png)

* You can **open** the **title section** of the Markdown document (`INSTALLATION`) by
  clicking its name `INSTALLATION` above the **outline**.
* Any **sub-section** can be opened by clicking its name in the tree.

For switching between viewing and editing of a section, see [View and Edit mode](#view-and-edit-mode).


### Document ~ Notebook <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 49; read: 2024-02-16 16:17:11; revision: 4; modified: 2024-02-16 15:23:08; -->
A **Markdown document** (file) is represented as a [Notebook](GETTING_STARTED.md#notebook) in MindForger:

| Markdown document | Notebook |
| --- | --- |
| the first heading `# My Trip` | the **name** of the Notebook |
| text below the first heading | the **description** of the Notebook |
| other headings | [Notes](#section---note) |
| file name, e.g. `my-trip.md` | created from the name when you create the Notebook |

💡 you can also use the Notebook in any other Markdown editor, it is a regular Markdown file.


### Section ~ Note <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 48; read: 2024-02-16 16:17:28; revision: 2; modified: 2024-02-16 15:21:32; -->
A Markdown document **section** is represented as a [Note](GETTING_STARTED.md#note) in MindForger:

| Markdown section | Note |
| --- | --- |
| heading, e.g. `## What to pack` | the **name** of the Note |
| text below the heading | the **text** of the Note |
| number of `#` characters | the **depth** of the Note in the outline |

For example, this Markdown document:

``` markdown
# My Trip
We leave on Friday.

# What to pack
Passport and shoes.

## For kids
Books and toys.

# Where to stay
Hotel by the lake.
```

is the Notebook *My Trip* with three Notes: *What to pack*, which has the child Note *For kids*, and *Where to stay*.


## Markdown format <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 38; read: 2024-02-16 16:17:29; revision: 3; modified: 2024-02-16 15:24:39; -->
[Markdown](https://daringfireball.net/projects/markdown/) is a plain text formatting syntax introduced by John Gruber.
Markdown allows you to write using an easy-to-read, easy-to-write plain text
format, easily rendered as HTML.

There are many flavors of Markdown. MindForger uses GitHub flavored Markdown - for the
Markdown syntax documentation please refer to:

* [John Gruber's Markdown syntax](https://daringfireball.net/projects/markdown/syntax) documentation
* [GitHub Markdown](https://docs.github.com/en/get-started/writing-on-github) documentation
* [GitHub flavored Markdown](https://github.github.com/gfm/) specification
* [Mermaid diagrams](https://mermaid.js.org/) documentation

Sub-sections of this section provide Markdown syntax
overview and rendering demonstration. If you read this documentation in MindForger,
open each section for **edit** to check the syntax,
and experiment with the **menu** `Format`.


### Text <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 27; read: 2024-02-16 16:17:29; revision: 1; modified: 2022-02-26 08:27:46; -->
`Monospace` text, *emph* text, **bold** text,
_italic_ text, __bold__ text, ~~deleted~~ text.

---

💡 edit this Note to see the syntax


### Keyboard keys <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 25; read: 2024-02-16 16:17:30; revision: 1; modified: 2022-02-26 08:27:46; -->
You can use <kbd>Alt-f b</kbd> to make the selected text bold.

---

💡 edit this Note to see the syntax <br/>
💡 click menu `Format/Keyboard` to format the selected text as a key.


### Images <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 23; read: 2024-02-16 16:17:31; revision: 1; modified: 2022-02-26 08:27:46; -->
See Markdown source of this Note to learn the **image** syntax.

Image from the web:

![MindForger logo](https://www.mindforger.com/images/mind-forger.png)

Image from the current workspace:

![MF screenshot](./HISTORY.mindforger.png)

---

💡 edit this Note to see the syntax <br/>
💡 click menu `Format/Image` or press <kbd>Alt-f g</kbd> to insert an image.


### Links <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 23; read: 2024-02-16 16:17:32; revision: 1; modified: 2022-02-26 08:27:46; -->
See Markdown source of this Note to learn the **link** syntax.

Link to the web:

* [MindForger home page](https://www.mindforger.com)

Automatic web link:

* https://github.com/dvorka/mindforger

Link to a Notebook in the current workspace:

* [MF history](./HISTORY.md)

Link to a Note in the current workspace:

* [MF motivation](ABOUT.md#why-mindforger)

Link to a file on the filesystem:

* [bash.bashrc](/etc/bash.bashrc)

Link to a directory on the filesystem:

* [/tmp](/tmp)

---

💡 edit this Note to see the syntax <br/>
💡 click menu `Format/Link` or press <kbd>Alt-f l</kbd> to insert a link.


### Smarty pants <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 28; read: 2024-02-16 16:17:34; revision: 2; modified: 2024-02-16 13:51:20; -->
Some Markdown tools replace plain characters with typographic ones, like
[SmartyPants](https://daringfireball.net/projects/smartypants/) does:

* curly " and '
* \`\`backticks''
* dashes a--ha and a---ha
* (tm) and (r) and (c)
* consecutive dots ...
* 1/4 1/2
* A^B and a^(b+2)

MindForger shows these characters **as you wrote them**. If you need typographic characters, write them directly,
e.g. “quotes”, em dash — or ½.

---

💡 edit this Note to see the syntax


### HR <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 29; read: 2024-02-16 16:17:35; revision: 1; modified: 2022-02-26 08:27:46; -->
Horizontal...

---
... rulers ...

***
... split the page horizontally.

___

💡 edit this Note to see the syntax


### List <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 27; read: 2024-02-16 16:17:35; revision: 1; modified: 2022-02-26 08:27:46; -->
Bullet list:

* why
    * ?
- how
    * !
+ what
    * .

Numbered list:

1. why
    1. ?
2. how
    1. ?
3. what
    1. ?

---

💡 edit this Note to see the syntax


### Tasks <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 27; read: 2024-02-16 16:17:35; revision: 1; modified: 2022-02-26 08:27:46; -->
Task list:

* [x] skip-gram
    * [ ] bag of words
* [X] GloVe vs. word2vec
    * [ ] word embedding
* [x] stemmer

---

💡 edit this Note to see the syntax


### Blockquote <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 27; read: 2024-02-16 16:17:36; revision: 1; modified: 2022-02-26 08:27:46; -->
Riddles in the dark:

> Bilbo and
> Gollum,
>> riddles
>>> in the dark

---

💡 edit this Note to see the syntax


### Tables <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 31; read: 2024-02-16 16:17:38; revision: 5; modified: 2024-02-16 16:12:30; -->
Pets:

Snake | Turtle
 ----- | ------
Karkulka | Ema

MindForger:

Frontend | Backend
:----- | :------
Qt | C++

---

Columns can be **aligned** to the left, to the right, or centered:

Left | Center | Right
:----- | :------: | ------:
This is frontend | This is middleware | This is backend
JS | ESB | C++

---

💡 edit this Note to see the syntax <br/>
💡 use menu `Format/Tables` to insert a table.


### Source code with syntax highlighting <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 29; read: 2024-02-16 16:17:38; revision: 1; modified: 2022-02-26 08:27:46; -->
There are multiple options for writing a block of source code in Markdown.

**IMPORTANT**: put an empty line before the code block.

---

1) Tab indentation - without the language and without syntax highlighting:

	public static void main(String[] args) {
		System.out.println("Hello!");
	}

---

2) Block fenced by backticks - start it with ` ```java ` and end it with ` ``` `:

```java
public static void main(String[] args) {
    System.out.println("Hello!");
}
```

or without the language:

```
public static void main(String[] args) {
    System.out.println("Hello!");
}
```

---

3) Block fenced by tildes - start it with `~~~java` and end it with `~~~`:

~~~java
public static void main(String[] args) {
    System.out.println("Hello!");
}
~~~

or without the language:

~~~
public static void main(String[] args) {
    System.out.println("Hello!");
}
~~~

---

💡 edit this Note to see the syntax


### Math <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 43; read: 2026-09-13 15:49:47; revision: 6; modified: 2026-09-13 15:49:47; -->
![i](USER_DOCUMENTATION.math.png)

MindForger renders math expressions using [KaTeX](https://katex.org/) (default, fast) or [MathJax](https://www.mathjax.org/) (legacy). Write an **inline** expression between single dollars, e.g. $x^2 + y^2 = z^2$, and a **block** expression between double dollars:

$$\frac{D\rho}{Dt} = 0$$

See [MathJax](#mathjax) section, [KaTeX documentation](https://katex.org/docs/supported.html) or [MathJax cheatsheet](https://math.meta.stackexchange.com/questions/5020/mathjax-basic-tutorial-and-quick-reference) for more examples.

Quadratic equation roots: when $a \ne 0$, there are two solutions to $ax^2 + bx + c = 0$ and they are

$$x = {-b \pm \sqrt{b^2-4ac} \over 2a}$$

Sum:

$$\sum_{i=0}^n i^2 = \frac{(n^2+n)(2n+1)}{6}$$

Limit:

$$\lim_{x\to 0} \frac{\sin x}{x} = 1$$

Square root:

$$\left(\frac{\sqrt x}{y^3}\right)$$

---

Alternatively you can use https://www.codecogs.com to render an
expression to an image and include it in Markdown.

---

💡 edit this Note to see the syntax <br/>
💡 if math expressions are **not** rendered, then **enable** them: menu `Knowledge/Preferences`, tab `Viewer`, option `Math support`


#### MathJax <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 45; read: 2026-09-13 15:49:24; revision: 6; modified: 2026-09-13 15:33:04; -->
![i](USER_DOCUMENTATION.mathjax.png)

Cheatsheet of the most common expressions - see also the complete [MathJax cheatsheet](https://math.meta.stackexchange.com/questions/5020/mathjax-basic-tutorial-and-quick-reference):

* use `$` for inline expressions, and `$$` for blocks
* superscript: $x^2$
* subscript: $x_i$
* superscript and subscript: $x^2_i$
* Greek letters:
  $\alpha, \beta, \delta ... \omega, \Delta, ... \Omega$
* groups: for `10^10` you get $10^10$, but `10^{10}` gives $10^{10}$
* parentheses: write `[` and `(` directly, and use `\{` for curly braces
* fraction: $\frac{2}{3}$ $\frac{a+b}{c-d}$
* root: $\sqrt{10}$ $\sqrt[3]{\frac xy}$
* power: $2^8$
* absolute value: $\vert{x}\vert$
* norm: $\Vert{x}\Vert$
* angle brackets: $\langle x, y \rangle$
* sum: $\sum x_i$
* integral: $\int x_i$ $\iint x_i$ $\iiint x_i$
* union: $x \cup y$, $\bigcup x$
* intersection: $x \cap y$, $\bigcap x$
* limit: $\lim_{x\to 0}$
* trigonometric functions: $\sin x$
* comparison: $\lt \gt \le \leq \leqq \leqslant \ge \geq \geqq \geqslant$
* not equal: $\neq$
* sets: $\cup \cap \setminus \subset \subseteq \subsetneq \supset \in \notin \emptyset \varnothing$
* combinatorics: $\binom{n+1}{2k}$
* arrows: $\to \rightarrow \leftarrow \Rightarrow \Leftarrow \mapsto$
* logic and proofs: $\land \lor \lnot \forall \exists \top \bot \vdash \vDash$
* dots: $\ldots$
* infinity and other symbols: $\infty \aleph_0 \nabla \partial$
* epsilon: $\epsilon \varepsilon$
* vectors and hats: $\hat x, \bar y, \overline{abc}, \vec x$

💡 use menu `Format/MathJax` to insert these expressions.


### Diagrams <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 47; read: 2026-10-18 18:53:06; revision: 47; modified: 2026-10-18 18:53:06; -->
MindForger supports [Mermaid](https://github.com/mermaid-js/mermaid) ([cheatsheet](https://github.com/JakeSteam/Mermaid)) to render **diagrams**.

Write the diagram code either to a code block with the language `mermaid`, or to `<div class="mermaid">`:

```mermaid
graph TD
D[Mermaid] --> DDD{decide}
DDD --> I(div)
I --> N[no background]
DDD --> C(code block)
C --> B[background]
```

**Diagram examples**:

Flowchart diagram:

```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```

Sequence diagram - it is written in `<div class="mermaid">`, which has a different background than the code block:

<div class="mermaid">
sequenceDiagram
    participant Alice
    participant John
    participant Bob
    Alice->>John: Hello John, how are you?
    loop Healthcheck
        John->>John: Fight against hypochondria
    end
    Note right of John: Rational thoughts <br/>prevail!
    John-->>Alice: Great!
    John->>Bob: How about you?
    Bob-->>John: Jolly good!
</div>

Gantt diagram:

``` mermaid
gantt
        dateFormat  YYYY-MM-DD
        title Gantt diagrams in MindForger
        section A section
        Completed task            :done,    des1, 2014-01-06,2014-01-08
        Active task               :active,  des2, 2014-01-09, 3d
        Future task               :         des3, after des2, 5d
        Future task2              :         des4, after des3, 5d
        section Critical tasks
        Completed task in the critical line :crit, done, 2014-01-06,24h
        Implement parser and jison          :crit, done, after des1, 2d
        Create tests for parser             :crit, active, 3d
        Future task in critical line        :crit, 5d
        Create tests for renderer           :2d
        Add to mermaid                      :1d
```

---

💡 edit this Note to see the syntax <br/>
💡 if diagram expressions are **not** rendered, then you must **enable** them: menu `Knowledge/Preferences`, tab `Viewer`, option `diagram support`


### Comments <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 27; read: 2024-02-16 16:17:40; revision: 1; modified: 2022-02-26 08:27:46; -->
If you want a **single line** or **multi-line** comment that
is strictly for yourself (readers of the converted
document should not be able
to see it, even with "view source"), you can (ab)use
link labels (made for reference style links),
which are available in the core Markdown specification.

**Single line comment**:

```
[comment]: # (This is a comment, you cannot see it)
```

**Multi-line comment**:

```
[comment]: # (This is a comment)
[comment]: # (that spans multiple lines)
[comment]: # (and you cannot see it)
```

Note that two conditions are **important**:

* Use `#` (and not any other delimiter allowed by the Markdown specification).
* Put an empty line before the comment. An empty line after the comment has no impact on the result.

---

If you need an **inline** comment, then use an HTML comment:

<pre><code>There is something &lt;!-- secret --&gt; you cannot see.</code></pre>


## Drag & Drop Images and Files <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 50; read: 2024-02-16 16:17:40; revision: 3; modified: 2024-02-16 15:24:09; -->
Drag:

* **file**
    * ... for example `.pdf`, presentation or `.zip` archive
* **image**
    * ... `.png`, `.gif`, ... or any other image

... and **drop** it to the Note or Notebook editor.

A dialog is opened where you choose how the image or file is added:

* check `copy image to workspace` or `copy link target to workspace` to store a **copy** in your workspace
* leave it unchecked to only **link** the file where it is - the link breaks when you move or delete the file

💡 a screenshot, or a selection copied in Gimp, Krita or any other graphics editor, can be **pasted** to the editor using <kbd>Ctrl-v</kbd>.


## Table of contents generator <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 61; read: 2024-02-16 16:18:00; revision: 10; modified: 2024-02-16 16:18:00; -->
[![v](https://img.youtube.com/vi/UVVF22xG4hY/0.jpg)](https://www.youtube.com/watch?v=UVVF22xG4hY)

MindForger can write the table of contents of your Notebook for you:

1. open the Notebook and [edit](#view-and-edit-mode) its title section, or any Note
1. place the cursor where you want to have the table of contents
1. choose menu `Format/Table of Contents`:
    - `Without tags` - the list of links to all Notes in the Notebook
    - `With tags` - the same list with [tags](#tags) next to the links

The table of contents is a regular text and it does **not** change when you add, rename or move Notes. Delete the old
one and generate it again.


## Link completion <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 41; read: 2024-02-16 16:18:01; revision: 5; modified: 2024-02-16 15:24:06; -->
[![v](https://img.youtube.com/vi/YCn0ZJfe4nU/0.jpg)](https://www.youtube.com/watch?v=YCn0ZJfe4nU)

Link another Notebook or Note while you are writing:

1. write the beginning of the Notebook or Note name
1. use <kbd>Ctrl-l</kbd> (<kbd>⌘-l</kbd> on macOS) or choose menu `Edit/Complete Link`
1. choose the link and hit <kbd>Enter</kbd>

The Markdown link to the Notebook or Note is written for you.


# Markdown IDE <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 30; read: 2024-02-16 16:18:02; revision: 2; modified: 2024-02-16 15:25:35; -->
MindForger is more than just a Markdown editor - it is an integrated development environment (**IDE**)
for the development of Markdown document collections (repositories, documentation, books, etc.):

* **multiple** Markdown documents can be opened in order to perform search, refactoring
  and analytics
* user-defined **stencils** can be used to quickly create new Notebooks and Notes
* Notebook **structure** can be easily changed with outliner-style operations
  on Notes
* Notes can be **refactored** within a Notebook or across different Notebooks


## Open Markdown directory <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 25; read: 2024-02-16 16:18:03; revision: 1; modified: 2022-02-26 08:27:46; -->
You can open **any** directory and MindForger will find
all Markdown files within the directory and its sub-directories
and open them for search, navigation and editing. Choose menu `Knowledge/Open/Directory with Markdowns`, or
run MindForger from the command line:

```
$ mindforger a-directory-with-interesting-content
```

For example, you can find an [interesting Git repository](https://github.com/dvorka/awesome-markdown-repositories),
clone it to your machine and open it with MindForger to easily navigate it.


### Multiple documents <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 23; read: 2024-02-16 16:18:03; revision: 2; modified: 2024-02-16 15:25:53; -->
![Image](USER_DOCUMENTATION.multiple-documents.png)

When you open a directory, every Markdown document in it is a [Notebook](#document---notebook):

* menu `View/Notebooks` shows all the documents
* menu `Find` [searches](#search) all the documents
* links between the documents work as links between Notebooks


## Stencils <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 21; read: 2024-02-16 16:18:04; revision: 1; modified: 2022-02-26 08:27:46; -->
![Image](USER_DOCUMENTATION.stencils.png)

A stencil is a **template** of a Notebook or a Note. If there is something you write or do **repeatedly**, like
meeting minutes or a project plan, write it once as a stencil. Then create new Notebooks or Notes from it
and change only what is different.

**Use** a stencil when you create a new Notebook or Note - choose it in the `Stencil` drop-down of
the dialog opened using menu `Notebook/New` or `Note/New`.

**Create** a stencil from the Notebook or Note you are viewing using menu `Notebook/Make Stencil` or `Note/Make Stencil`.

Stencils are stored in your [workspace](#mindforger-repository):

```
<workspace>/
├── ...
└── stencils
    ├── notebooks
    └── notes
```

MindForger is shipped with an initial set of stencils for software analysis and design, a business plan, SWOT analysis, the [GROW model](#grow-model),
[SMART goals](#smarter-goals), etc.

💡 you can also add a stencil by copying a Markdown file to the `stencils/notes` or `stencils/notebooks` directory.


## Refactoring <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 19; read: 2024-02-16 16:18:04; revision: 1; modified: 2022-02-26 08:27:46; -->
![Image](USER_DOCUMENTATION.note-refactoring.png)

The hierarchy of **Notes** (Markdown document sections) can be easily
changed using operations introduced by [outliners](https://en.wikipedia.org/wiki/Outliner).
A **Note** can be...

* moved up or down among its neighbors
* demoted ~ moved one level deeper, below another Note
* promoted ~ moved one level up, closer to the top
* moved under any other Note, or to another Notebook
* ... and more

To move a Note, choose it in the **outline** (tree of Notes
on the left) and use either menu `Note` or [keyboard shortcuts](#outliner).

💡 to split a long Note, select a part of its text in the editor and choose menu `Edit/Extract` - it becomes a new Note.


### Note refactoring <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 19; read: 2024-02-16 16:18:05; revision: 1; modified: 2022-02-26 08:27:46; -->
A Note (Markdown section) can be moved, along with its child Notes,
to another Notebook (Markdown document):

1. choose the **source** Note in the tree of Notes
1. choose menu `Note/Move to Notebook` and specify the **target** Notebook


## Home notebook <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 19; read: 2024-02-16 16:18:05; revision: 1; modified: 2022-02-26 08:27:46; -->
You can mark any Notebook as **home** and open it at any time using menu `View/Home Notebook` (<kbd>Ctrl-Shift-h</kbd>).

Open the Notebook and use menu `Notebook/Make Home` to **set** or unset it.

💡 do you want to see the home Notebook when MindForger **starts**? Choose menu `Knowledge/Preferences`, tab `Application`, and set the
startup view to `Home Notebook`.


# Search <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 17; read: 2024-02-16 16:18:05; revision: 1; modified: 2022-02-26 08:27:46; -->
Finding a specific Notebook or Note is one of the
most important MindForger features:

| Find by | Menu | Shortcut |
| --- | --- | --- |
| [text](#fulltext) | `Find/Full-text Search` | <kbd>Ctrl-Shift-f</kbd> |
| [name](#name) of a Notebook | `Find/Find Notebook by Name` | <kbd>Ctrl-Shift-b</kbd> |
| [name](#name) of a Note | `Find/Find Note by Name` | <kbd>Ctrl-Shift-n</kbd> |
| [tags](#tag) of a Notebook | `Find/Find Notebook by Tags` | <kbd>Ctrl-Shift-x</kbd> |
| [tags](#tag) of a Note | `Find/Find Note by Tags` | <kbd>Ctrl-Shift-a</kbd> |
| [statistics](#read-write-statistics) | `Find/Find Note by Metadata` | <kbd>Ctrl-Shift-m</kbd> |
| [meaning](#semantic-search-and-domains) | `Find/Find by Semantics` | <kbd>Ctrl-Shift-q</kbd> |

Where MindForger searches:

* no Notebook is opened, e.g. you are in `View/Notebooks` - **all** Notebooks and Notes
* a Notebook is opened - **only** Notes of this Notebook

On macOS use <kbd>⌘</kbd> instead of <kbd>Ctrl</kbd>, and <kbd>⌘-f</kbd> for the full-text search.


## Fulltext <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 17; read: 2024-02-16 16:18:06; revision: 1; modified: 2022-02-26 08:27:46; -->
Use menu `Find/Full-text Search` to search the **text** of Notebooks and Notes:

1. type what you remember
1. choose how to match it: `Exact`, `Ignore case` or `Regular expression`
1. click <kbd>Search</kbd>
1. choose a Note in the result to see its text with the **highlighted** match
1. click <kbd>Open</kbd>

If a Notebook is opened, then **only** its Notes are [searched](#search).

💡 while you are editing a Note, the same shortcut searches the text in the editor.


## Name <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 17; read: 2024-02-16 16:18:06; revision: 1; modified: 2022-02-26 08:27:46; -->
Use menu `Find/Find Notebook by Name` or `Find/Find Note by Name`
to search for **Notebooks** or **Notes** by name. The result is updated as you
write the name in the dialog.

If a Notebook is opened, then `Find Note by Name` searches **only** its Notes.


## Tag <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 18; read: 2024-02-16 16:18:06; revision: 1; modified: 2022-02-26 08:27:46; -->
Use menu `Find/Find Notebook by Tags` or `Find/Find Note by Tags`
to search for **Notebooks** or **Notes** by [tags](#tags). The result is updated as you
add and remove tags in the dialog.

If a Notebook is opened, then `Find Note by Tags` searches **only** its Notes.

💡 menu `View/Tags` shows all the tags you use.


# Thinking Notebook <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 15; read: 2024-02-16 16:18:06; revision: 1; modified: 2022-02-26 08:27:46; -->
MindForger aims to mimic the human mind - **learning**, **recalling**,
**recognition**, **associations**, **forgetting** - in order to achieve
synergy with your mind and make your searching, reading and writing more
productive:

* **[learning](#learning)**: MindForger loads Markdown documents, parses them and builds a [knowledge graph](#knowledge-graph-navigator)
* **[recalling](#search)**: you can find Notebooks and Notes by text, name, tags or meaning
* **[recognition](#recognize-what-matters)**: MindForger is able to recognize people, organizations, places, ... in your Notes
* **[associations](#tayr--think-as-you-read)**: MindForger suggests relevant Notes as you browse, read and edit Notebooks and Notes
* **[forgetting](#forgetting)**: MindForger shows you only what matters now, similarly to the human mind


## Learning <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 13; read: 2024-02-16 16:18:06; revision: 1; modified: 2022-02-26 08:27:46; -->
MindForger **learns** when it opens your Notebooks. It reads:

* **text** and **names** of Notebooks and Notes, to [search](#search) and [link](#auto-linking) them, and to find out which of them are similar
* **hierarchy** of Notes, [tags](#tags) and [relationships](#relationships), to show them in the [knowledge graph](#knowledge-graph-navigator)
* **timestamps** and **number** of [reads and writes](#read-write-statistics), to know what is important for you now

MindForger can learn from:

* a [MindForger repository](#mindforger-repository), also called a workspace, where you manage your knowledge
* a single [Markdown file](#open-markdown-file)
* [multiple Markdown files](#open-markdown-directory) in a directory and its sub-directories


### MindForger repository <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 15; read: 2024-02-16 16:18:07; revision: 1; modified: 2022-02-26 08:27:46; -->
A MindForger repository, also called a [workspace](GETTING_STARTED.md#workspace), is a directory with a specific
[structure](DEVELOPER_DOCUMENTATION.md#repository-layout)
where MindForger stores your **knowledge**. It contains Markdown
files ([Markdown hosted DSL](DEVELOPER_DOCUMENTATION.md#markdown-hosted-dsl))
which allow you to get the most out of MindForger.

If you run MindForger without parameters, then it opens the
repository you used the last time. If there is no repository yet, then it is created
on the first start in:

```
~/mindforger-repository
```

The repository structure looks like this:

```
mindforger-repository/
├── limbo
├── memory
├── mind
└── stencils
    ├── notebooks
    └── notes
```

| Directory | What is there |
| --- | --- |
| `memory` | your Notebooks, images and attachments |
| `limbo` | [deprecated](#limbo) Notebooks |
| `stencils` | [stencils](#stencils) for new Notebooks and Notes |
| `mind` | [Notebook shelves](GETTING_STARTED.md#notebook-shelf) |

Create another repository using menu `Knowledge/New/Workspace`, and open it using menu `Knowledge/Open/Workspace`.


## Metadata <!-- Metadata: type: Note; tags: todo; created: 2022-02-26 08:27:46; reads: 18; read: 2024-02-16 16:18:21; revision: 2; modified: 2024-02-16 16:18:21; -->
Besides the text, MindForger remembers **metadata** - information about your Notebooks and Notes:

| Metadata | Notebook | Note | Who sets it |
| --- | --- | --- | --- |
| [tags](#tags) | ✔ | ✔ | you |
| [progress](#progress) | ✔ | ✔ | you |
| [importance and urgency](#urgency-and-importance) | ✔ | | you |
| [deadline](#deadlines) | | ✔ | you |
| [read/write statistics](#read-write-statistics) | ✔ | ✔ | MindForger |

**Change** metadata as follows:

1. [edit](#view-and-edit-mode) the Notebook or Note
1. click the <kbd>Properties</kbd> button at the bottom of the editor (<kbd>Alt-Enter</kbd>, <kbd>⌘-Enter</kbd> on macOS)
1. make your changes and close the dialog
1. click <kbd>Save & Leave</kbd>

Metadata are stored in the Markdown file as comments next to the names of Notes, so other Markdown tools do not show them.


### Tags <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 21; read: 2024-02-16 16:18:25; revision: 1; modified: 2022-02-26 08:27:46; -->
A **tag** is a label, e.g. `important`, `todo` or `recipe`. Use tags to group Notebooks and Notes which belong together even if they
are in different places.

**Add** a tag when you create a Notebook or a Note, or later in its [properties](#metadata). Write a new tag, or
choose one which you already use.

What you can do with tags:

* see all of them in menu `View/Tags`
* [find](#tag) Notebooks and Notes by tags
* show only Notebooks with the given tags using [Tag Scope](#tag-scope)
* organize your work using [Organizers](#organizers--tag-based-aspects)

Well-known tags like `important`, `todo`, `wip`, `done`, `personal` or `later` have their own color.

💡 use just a few tags, and use them consistently. If every Note has its own tag, tags do not help you to find anything.


### Read/write statistics <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 15; read: 2024-02-16 16:18:26; revision: 1; modified: 2022-02-26 08:27:46; -->
MindForger counts how many times you read and changed your Notebooks and Notes, and remembers when it was:

| Column | Meaning |
| --- | --- |
| `Rs` | number of reads |
| `Ws` | number of writes |
| `Modified` | when it was changed the last time |

You can see the statistics in the list of Notebooks (menu `View/Notebooks`) and in the outline of a Notebook. What they are good for:

* menu `View/Recent Notes` shows what you worked with recently
* menu `Find/Find Note by Metadata` sorts Notes by reads, writes, size or date - find what you use the most, or what you have not opened for years
* [Time Scope](#time-scope) hides what you have not used for a long time

💡 reads are saved to your Markdown files. If you do not want files to change when you only read them, e.g. because you keep them in Git, uncheck
`save reads metadata` in menu `Knowledge/Preferences`, tab `Mind`.


### Progress <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 15; read: 2024-02-16 16:18:26; revision: 1; modified: 2022-02-26 08:27:46; -->
**Progress** tells how much of the work is done, in %. Use it for anything you want to finish: a book you read, a chapter you write, or a task.

Set the progress in the [properties](#metadata) of a Notebook or a Note. You can see it in the column `Done`:

* in the list of Notebooks (menu `View/Notebooks`)
* in the outline of a Notebook for its Notes

Progress is set by **you**, MindForger does not calculate the progress of a Notebook from its Notes.


### Deadlines <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 15; read: 2024-02-16 16:18:26; revision: 1; modified: 2022-02-26 08:27:46; -->
A **deadline** is the date when the work described in a Note has to be done:

1. [edit](#edit-note) the Note
1. click the <kbd>Properties</kbd> button (<kbd>Alt-Enter</kbd>, <kbd>⌘-Enter</kbd> on macOS)
1. check `Deadline`, and choose the date
1. close the dialog, and click <kbd>Save & Leave</kbd>

MindForger does **not** remind you of deadlines. To see all Notes which have one, open menu `Find/Find by Semantics`, tab `Query`, and run:

``` text
?note HAS mf/deadline: ?date
```


### Things and types <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 15; read: 2024-02-16 16:18:26; revision: 1; modified: 2022-02-26 08:27:46; -->
You can say **what** a Notebook or a Note is about: a person, a book, a project or anything else. Then it is not just a text with a name,
but a **thing** of a certain **type**, and MindForger can answer questions like *Which books did I like?*

Types are called **classes** and you define them yourself. See [Semantic Memory](SEMANTIC_MEMORY.md), in particular:

* [how it works](SEMANTIC_MEMORY.md#how-it-works)
* [classes](SEMANTIC_MEMORY.md#classes--is--extends-and-about)


### Relationships <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 17; read: 2024-02-16 16:18:26; revision: 1; modified: 2022-02-26 08:27:46; -->
A **relationship** says how two things are related, e.g. a book *is written by* a person, or a task *depends on* another task. It tells more than
a link, which only says that there is something else to read.

See how to write relationships and how to use them in [Semantic Memory](SEMANTIC_MEMORY.md):

* [claims](SEMANTIC_MEMORY.md#claim) - how to write a relationship
* [asking questions](SEMANTIC_MEMORY.md#ask) - how to use relationships to find an answer
* [navigating the graph](SEMANTIC_MEMORY.md#navigate-the-graph) - how to see relationships


## Auto-linking <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 21; read: 2024-02-16 16:18:27; revision: 5; modified: 2024-02-16 14:02:38; -->
![Autolinking](USER_DOCUMENTATION.autolinking.png)

Autolinking finds names of your Notebooks and Notes in the text you are viewing,
and automatically shows them as links. All links in the screenshot above were added this way -
the source text (Markdown) is just a plain text without links.

Autolinking helps you to immediately find what else you wrote about the subject, and
it also saves your time - you don't have to create, change and maintain links in your Notes.

Tips and tricks:

* Autolinking can be quickly toggled using menu `Knowledge/Autolink` (<kbd>Ctrl-Shift-l</kbd>).
* If a Note name contains `:`, then **only** the text preceding `:` is used for matching.
    * Example: if the Note name is "GPS: Global Positioning System", then the text is searched for "GPS" only,
      as it brings more matches.
* The **first letter** of the name can be both upper-case and lower-case.
    * Example: if the Note name is "Stencils", then the text is searched **also** for "stencils".


## TaYR: Think as you Read <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 15; read: 2024-02-16 16:18:27; revision: 1; modified: 2022-02-26 08:27:46; -->
![TAYR](USER_DOCUMENTATION.tayr.png)

MindForger is able to **suggest relevant Notes** as you browse and
read:

* relevant Notes are found for the Notebook or Note which is currently **selected**
* relevant Notes are shown in the **lower left corner** in the `Associations` tab
* the colored bar indicates **how relevant** the Note is - point the mouse at it to see the exact score

Notes are relevant if they use the same words or have the same [tags](#tags). Words which are rare in your Notes are more important than
the common ones.

In the screenshot above you can see relevant Notes (lower left corner) for the selected
Note `My 3D Printer MK2S by Prusa RESEARCH`.

💡 if there are no associations, check that menu `Knowledge/Think` is enabled. See also: [think vs. sleep mode](INSTALLATION.md#think-vs--sleep-mode)


## TaYW: Think as you Write <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 13; read: 2024-02-16 16:18:28; revision: 1; modified: 2022-02-26 08:27:46; -->
![TAYW](USER_DOCUMENTATION.tayw.png)

MindForger is able to **suggest relevant Notes** as you write in the editor:

* relevant Notes are found for the **word under the cursor**
* relevant Notes are shown in the **lower left corner** in the `Associations` tab
* the colored bar indicates **how relevant** the Note is

In the screenshot above you can see relevant Notes (lower left corner) for the
word `graph` (notice the cursor between the letters `g` and `r` on the current line with the light-gray background).


## TaYB: Think as you Browse <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 15; read: 2024-02-16 16:18:28; revision: 1; modified: 2022-02-26 08:27:46; -->
![Navigator](USER_DOCUMENTATION.knowledge-graph-navigator.png)

When you browse the [knowledge graph](#knowledge-graph-navigator), MindForger shows what is **around** the thing you are looking at: parents and children,
tags, links and [relationships](#relationships). You don't have to know what you are looking for - choose what looks interesting, and it
becomes the new center of the graph.

It is useful when you:

* return to a subject after a long time and want to **remember** what you know about it
* look for **connections** you did not notice, e.g. two projects with the same tag
* want to see what is **missing**, e.g. a Note which is not connected to anything


## TaYS: Think as you Search <!-- Metadata: type: Note; tags: todo; created: 2022-02-26 08:27:46; reads: 26; read: 2024-02-16 16:18:36; revision: 6; modified: 2024-02-16 16:18:36; -->
MindForger helps you even if you do not know the exact words:

* [find by name](#name) and [by tags](#tag) update the result with every character or tag, so you can change your mind as you search
* [full-text search](#fulltext) shows the text of found Notes, so you can check them without opening
* [semantic search](#semantic-search-and-domains) answers questions in your own words
* when you open a Note, [associations](#tayr--think-as-you-read) suggest where to go next


## Knowledge graph navigator <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 23; read: 2024-02-16 16:18:37; revision: 2; modified: 2024-02-16 15:27:00; -->
> _"I hear, and I forget; I see, and I remember." -- Chinese proverb_

**Knowledge graph navigator** allows you to browse Notebooks, Notes, tags and other things **visually**.

Open it using menu `View/Knowledge Graph Navigator`, the toolbar, or <kbd>Ctrl-Shift-k</kbd> (<kbd>⌘-Shift-k</kbd> on macOS). The thing you are viewing
becomes the center of the graph. Then click anything in the graph to move there.

| Key | Menu | What it does |
| --- | --- | --- |
| arrows, <kbd>Enter</kbd> | | choose a thing and open it |
| <kbd>Backspace</kbd> | `Navigate/Back` | return to the previous thing |
| <kbd>Home</kbd> | `Navigate/Knowledge` | go to the root of your knowledge |
| <kbd>2</kbd>, <kbd>1</kbd> | `Navigate/Two steps` | show also what is related to neighbors, or only neighbors |
| <kbd>z</kbd>, <kbd>Shift-z</kbd> | `Navigate/Zoom in`, `Zoom out` | make the graph bigger or smaller |
| <kbd>e</kbd>, <kbd>Shift-e</kbd> or mouse wheel | `Navigate/Stretch edges`, `Shrink edges` | make lines longer or shorter |
| <kbd>Space</kbd> | `Navigate/Shuffle` | arrange the graph in a different way |

Is there too much in the graph? Hide relationships, links, structure or tags in the menu `Navigate`.

See also: [navigate the graph](SEMANTIC_MEMORY.md#navigate-the-graph) of the semantic memory.


## Scopes <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 26; read: 2024-02-16 16:18:38; revision: 2; modified: 2024-02-16 15:28:08; -->
A scope tells MindForger to show only **a part** of your Notebooks and Notes. Nothing is deleted - clear the scope, and everything is back.

MindForger works with two types of scopes:

* [Time Scope](#time-scope) - only what you used recently
* [Tag Scope](#tag-scope) - only Notebooks with the given tags

Set both of them using menu `Knowledge/Scope`.


### Time Scope <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 23; read: 2024-02-16 16:18:38; revision: 1; modified: 2022-02-26 08:27:46; -->
Set the **time** scope as follows:

1. open menu `Knowledge/Scope`
1. check `show Notebooks/Notes modified or viewed in recent`
1. set years, months, days, hours and minutes
1. click <kbd>Set</kbd>

To switch it off, uncheck the option.

---

Why is it useful? Consider the following situations:

* Internal systems of your company change over the years, or you change the company. Each time there is a
  different Wi-Fi configuration, video conference setup or payslip system. Therefore there are **multiple**
  how-tos in your memory (or in your Notes), but you want to use only the **recent** one. At the same time you do not want to
  delete the previous how-tos, as they can be useful in different situations.

* You learned how to divide two long numbers by hand as a child.
  Then you did **not** need this skill **for years**, as you use a calculator.
  When you want to teach your child how to do it,
  you have to find it deep in your memory.

This is where the **time scope** comes in - you can restrict what you see by **time**. For example:

* you work on a project and want to see only Notes you used **today**
* you want to work only with Notes which you used in the last **18 months**

What the time scope does:

* **List of Notebooks**: only Notebooks within the scope are shown.
* **Tree of Notes** in a Notebook: only Notes within the scope are shown. If a Note **is** in the scope and its parent Notes are **not**,
  then the parents are shown as well.
* **New** Notebooks and Notes can be created as usual.

⚠ Be careful when you change a Notebook with hidden Notes:

* **Delete** or **move** a Note, and its child Notes are deleted or moved as well, **including those you don't see**.
* **Promote**, **demote**, move **up** or **down** a Note, and it may look like nothing happened - the Note was moved
  above or below a Note which is hidden.


### Tag Scope <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 15; read: 2024-02-16 16:18:39; revision: 1; modified: 2022-02-26 08:27:46; -->
Set the **tag** scope as follows:

1. open menu `Knowledge/Scope`
1. check `show Notebooks with the following tags`
1. add tags
1. click <kbd>Set</kbd>

To switch it off, uncheck the option.

---

The tag scope limits what you see only to Notebooks which have **all** the given tags. It's useful when you work with
a bigger workspace and you don't want to be distracted by unrelated Notebooks.

The tag scope can be combined (`AND`) with the [time scope](#time-scope).


## Recognize what matters <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 18; read: 2024-02-16 16:18:50; revision: 2; modified: 2024-02-16 15:29:03; -->
Your Notes are full of names, dates and facts. MindForger helps you to **recognize** them in the text, and then to **find** Notes by what they
mean, not only by the words they contain:

* [Named-entity recognition](#named-entity-recognition) finds people, organizations and places
* [Semantic search](#semantic-search-and-domains) answers your questions


### Named-entity recognition <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 19; read: 2024-02-16 16:18:51; revision: 1; modified: 2022-02-26 08:27:46; -->
![Image](USER_DOCUMENTATION.ner.png)

**Named-entity recognition** (NER) finds names of people, organizations, places, or anything else in the text of your Notes:

1. view a Note, and open menu `Note/Semantics/Recognize Entities...`
    - or menu `Notebook/Semantics/Recognize Entities...` for the whole Notebook
1. choose what you want to find, e.g. people and cities
1. click <kbd>Find</kbd>
1. check what was found, and save it

New names are found by [Wingman](#wingman), so it has to be [configured](#llm-provider-configuration) first. Nothing is saved without your approval.

See [NER in Semantic Memory](SEMANTIC_MEMORY.md#ner--people--companies--places) for details.


### Semantic search and domains <!-- Metadata: type: Note; tags: todo; created: 2022-02-26 08:27:46; reads: 17; read: 2024-02-16 16:18:56; revision: 4; modified: 2024-02-16 16:18:56; -->
**Semantic search** looks for the **meaning** instead of words. Open menu `Find/Find by Semantics` (<kbd>Ctrl-Shift-q</kbd>):

* tab `Ask` - ask a question in your own words, e.g. *Which books did Arthur C. Clarke write?* You need [Wingman](#wingman) for this.
* tab `Query` - write an exact query, e.g. `?b IS book, ?b HAS rating >= 4`

The answer comes from **your** Notes. To get good answers, tell MindForger what your Notes are about, e.g. that one is a *book* and another is a *person*.
Such a set of words for one **domain** - books, health, or your project - is called an [Ontology](SEMANTIC_MEMORY.md#ontology).

See [Semantic Memory](SEMANTIC_MEMORY.md) to learn how to do it step by step.


## Forgetting <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 17; read: 2024-02-16 16:19:03; revision: 1; modified: 2022-02-26 08:27:46; -->
> Motto: "Computers need to forget". -- [Viktor Mayer-Schönberger](http://blog.mindforger.com/2007/11/computers-need-to-forget.html)

Before I dive into MindForger features, let me ask
a few questions to explain the motivation behind
forgetting and scoping:

* Do we forget, or do we simply not remember?
* When do we forget?
* How and where exactly does forgetting happen in our minds?
* If we remember something, can it be forgotten?
* Do we need to forget, and why?

I believe that if a concept makes it to the long-term memory
(LTM), then it can never be forgotten. It is in the LTM and
it will always be there. The only question is how many
associations it has. In the worst case, there is no association path
to it - it ends up as an island, or rather an orphan. If it is not recalled or
used for a long time, its associations get weaker and weaker,
and the concept dives deeper and deeper into the LTM. However,
it is always there. Thus it is just about the lookup.
In my experience, a strong emotional experience or a
return to the deeper paths of the LTM (talking with your friends
or family about your early childhood) helps to recall such
concepts. In the latter case, it even binds them strongly
to the upper levels of the LTM and
refreshes the memories, so that you can recall them later
much more easily.

If it were not possible to select what we sense, and everything we sense was stored in our
memory, its capacity would be used up very soon.

MindForger, as a computer program, needs to forget too. But
forgetting does **NOT** mean deleting information.

MindForger keeps **all** the Notebooks you have ever written
(see [Limbo](#limbo)), but it shows you only what is in
the [scope](#scopes) you choose.


### Limbo <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 26; read: 2024-02-16 16:19:06; revision: 5; modified: 2024-02-16 16:19:06; -->
[![v](https://img.youtube.com/vi/gtGbCdb_7c8/0.jpg)](https://www.youtube.com/watch?v=gtGbCdb_7c8)

MindForger does **not** **delete** Notebooks. Menu `Notebook/Deprecate` moves them to a place called **Limbo** - the directory
`limbo` in your [workspace](#mindforger-repository).

Menu `View/Limbo` opens the directory in your file manager, where you can:

* **restore** a Notebook - move its file back to the `memory` directory, and open the workspace again
* **delete** a Notebook permanently - delete its file

⚠ **Notes** do not go to Limbo. Menu `Note/Delete` deletes the Note **along with its child Notes**, and it cannot be undone.

💡 I personally keep my workspace in Git, which gives me the full history of Notebooks and Notes. This is also
why I don't want to duplicate this (already sophisticated) functionality in MindForger.


# Productivity <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 21; read: 2024-02-16 16:19:06; revision: 1; modified: 2022-02-26 08:27:46; -->
MindForger aims to help you when you study, write a document/paper/article/book or
want to achieve a goal.

Therefore it enables you to...

* prioritize Notebooks using [urgency and importance](#urgency-and-importance)
* decide what to do first and what to do next using the [Eisenhower matrix](#eisenhower-matrix)
* see the state of your work on a [Kanban](#kanban-on-tags) board
* track [progress](#progress) in %
* specify [deadlines](#deadlines) for Notes


## Urgency and Importance <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 23; read: 2024-02-16 16:19:07; revision: 1; modified: 2022-02-26 08:27:46; -->
![Image](USER_DOCUMENTATION.importance-urgency-edit.png)

When you create a **Notebook** (menu `Notebook/New`) or edit it (the <kbd>Properties</kbd> button in the editor), you
can specify:

* **importance** ~ how much the Notebook matters
* **urgency** ~ how soon you have to work on it

![Image](USER_DOCUMENTATION.importance-urgency-view.png)

Both of them are shown in the list of Notebooks (menu `View/Notebooks`) and decide where the Notebook is in the [Eisenhower matrix](#eisenhower-matrix).


### Eisenhower matrix <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 29; read: 2024-02-16 16:19:08; revision: 1; modified: 2022-02-26 08:27:46; -->
![Image](USER_DOCUMENTATION.eisenhower-matrix.png)

The [Eisenhower matrix](https://en.wikipedia.org/wiki/Time_management#The_Eisenhower_Method) is a time management tool which helps you to prioritize tasks. It is named after
Dwight D. Eisenhower, the 34th President of the United States, who quoted: "I have two kinds of problems, the urgent and the important. The urgent are not important, and the important are never urgent."

Tasks are divided into four quadrants by their [importance and urgency](#urgency-and-importance):

| | Urgent | Not urgent |
| --- | --- | --- |
| **Important** | **Do** it now, and personally - crises, deadlines, problems | **Schedule** it, and do it personally - relationships, planning, recreation |
| **Not important** | **Delegate** it - interruptions, meetings, activities | **Drop** it - time wasters, trivia |

MindForger shows your **Notebooks** in the matrix:

1. set [importance and urgency](#urgency-and-importance) of your Notebooks
1. open menu `View/Organizers`
1. open `Eisenhower Matrix`


## Organizers: tag-based aspects <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 46; read: 2024-02-16 16:19:14; revision: 6; modified: 2024-02-16 16:19:14; -->
[![v](https://img.youtube.com/vi/Tje2mso7jNY/0.jpg)](https://www.youtube.com/watch?v=Tje2mso7jNY)

An **Organizer** shows Notebooks and Notes on a board with four parts. Each part has its [tags](#tags), and
shows Notebooks and Notes which have them. The same Note can be on more boards, for example on one for your project and on another for this week.

Create an Organizer:

1. open menu `View/Organizers`
1. choose menu `Organizer/New`
1. type in the name
1. choose how to **view** it: [Eisenhower Matrix](#eisenhower-matrix-on-tags) or [Kanban](#kanban-on-tags)
1. choose **tags** for each quadrant or column
1. choose what to show in `Filter by`: Notebooks, Notes, or both
1. if you want to see Notes of a single Notebook only, choose it as the `Notebook scope`
1. click <kbd>Create</kbd>

Work with it:

| To do | Linux and Windows | macOS |
| --- | --- | --- |
| go to the next quadrant or column | <kbd>Tab</kbd> | <kbd>Tab</kbd> |
| move a Notebook or Note to the next one | <kbd>Ctrl-Right</kbd> | <kbd>⌘-]</kbd> |
| move it to the previous one | <kbd>Ctrl-Left</kbd> | <kbd>⌘-[</kbd> |

When you move a Notebook or Note, MindForger changes its tags for you.


### Eisenhower matrix on tags <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 41; read: 2024-02-16 16:19:15; revision: 6; modified: 2024-02-16 15:35:56; -->
![i](USER_DOCUMENTATION.eisenhower-matrix.png)

The built-in [Eisenhower matrix](#eisenhower-matrix) shows Notebooks by their importance and urgency. If you want to prioritize also **Notes**, or
to have a matrix for each of your projects, create your own one with tags:

1. [create an Organizer](#organizers--tag-based-aspects) and view it as `Eisenhower Matrix`
1. choose tags for quadrants, for example:

| Quadrant | Tag | What to do |
| --- | --- | --- |
| upper right | `do-first` | important and urgent - do it as soon as possible |
| lower right | `schedule` | important, but not urgent - plan time for it |
| upper left | `delegate` | urgent, but not important - ask somebody else |
| lower left | `eliminate` | neither urgent, nor important - do not do it |

Then add these tags to your Notes, and they will show up in the matrix.


### Kanban on Tags <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 33; read: 2024-02-16 16:19:15; revision: 8; modified: 2024-02-16 15:40:33; -->
[![v](https://img.youtube.com/vi/Tje2mso7jNY/0.jpg)](https://www.youtube.com/watch?v=Tje2mso7jNY)

**Kanban** is a method of managing work which originated in the Toyota Production System in the late 1940s. The word "Kanban" means "signboard" or "visual signal" in Japanese.

Work is represented as cards on a board with **columns** for the **stages** of work, such as **"To Do"**, **"In Progress"**, and **"Done"**. You can see at a glance what is being done and where it got stuck.

The key principles are to visualize the work, to limit the work in progress, and to improve continuously.

Create your Kanban board in MindForger:

1. [create an Organizer](#organizers--tag-based-aspects) and view it as `Kanban`
1. choose tags for columns, for example `todo`, `wip` and `done`
1. add the tag `todo` to [Notes](GETTING_STARTED.md#note) with your tasks
1. open the Organizer, and move Notes from column to column as you work on them

💡 keep the column `wip` short - finish what you started before you start something new.


# Machine learning: NLP <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 21; read: 2024-02-16 16:19:16; revision: 1; modified: 2022-02-26 08:27:46; -->
> _"Artificial intelligence will overcome natural intelligence soon. However, natural stupidity can never be replaced by the artificial one." -- Jára da Cimrman_

MindForger uses **natural language processing** (NLP) to understand your Notes. It runs on your computer, and it is used to:

* find [similar Notes](#tayr--think-as-you-read) as you read and write - Notes which share words, especially the rare ones, are similar
* find [names of your Notes](#auto-linking) in the text

Large language models are used only if you configure [Wingman](#wingman).

If you want to use your Notes in your own machine learning experiments, [export](#csv-export) them to CSV.


## CSV export <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 26; read: 2024-02-16 16:19:17; revision: 13; modified: 2024-02-16 15:53:09; -->
![i](USER_DOCUMENTATION.export-workspace-to-csv.png)

You can export a [workspace](GETTING_STARTED.md#workspace) to a comma-separated values (CSV) file:

1. open menu `Knowledge/Export/CSV`
1. the export dialog is opened:
    - type in the file name and choose the directory
    - choose whether you want to encode [tags](#tags) using
      **one-hot encoding** (OHE) - each tag has its own column with `1` or `0`
    - if you have many tags, set the minimum tag cardinality to skip tags which are used only a few times
1. click <kbd>Export</kbd> to export the workspace

There is one row for each Notebook and Note with its name, text, depth, number of reads and writes, and timestamps.


# Coaching <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 22; read: 2024-02-16 16:19:17; revision: 6; modified: 2024-02-16 16:00:23; -->
<!-- reuse any help / text that I have in GAE MindForger -->

(Auto) **coaching** is a self-improvement process in which you give yourself guidance, support, and feedback to achieve personal or professional goals. It involves self-reflection, setting goals, creating action plans, and monitoring progress.

MindForger can be used as an **auto coaching tool** - it has [stencils](#stencils) with questions and structure for well-known coaching methods.


## GROW model <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 23; read: 2024-02-16 16:19:18; revision: 5; modified: 2024-02-16 15:58:48; -->
![Image](USER_DOCUMENTATION.screenshot-grow-model.png)

The **GROW model** is a popular (auto) **coaching** framework that is used to structure a conversation or coaching session. GROW stands for:

1. **Goal**: What do you want to achieve?
1. **Reality**: Where are you now?
1. **Options**: What could you do?
1. **Way Forward**: What will you do, and when?

Use it in MindForger:

1. choose menu `Notebook/New`
1. choose `GROW` in the `Stencil` drop-down, and create the [Notebook](GETTING_STARTED.md#notebook)
1. answer the **questions** in its Notes


## SMARTER goals <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 20; read: 2024-02-16 16:19:18; revision: 2; modified: 2024-02-16 16:00:13; -->
SMARTER is a framework used to set effective and measurable **goals**. It stands for:

1. **Specific**: Goals should be clear and well-defined. Avoid vague or general statements. Specify what exactly you want to achieve.
1. **Measurable**: Goals should be quantifiable so that progress can be easily tracked. Include specific criteria or indicators to measure success.
1. **Attainable**: Goals should be realistic and within reach. Consider the resources, skills, and time available to achieve the goal.
1. **Relevant**: Goals should be aligned with your overall objectives and have significance to your life or work. Ensure they are worthwhile and meaningful.
1. **Time-bound**: Goals should have a clear deadline or timeline. Set specific dates to create a sense of urgency and to keep yourself accountable.
1. **Evaluate**: Continuously monitor and evaluate progress towards your goals. Assess whether adjustments or improvements are needed.
1. **Readjust**: Adapt or readjust your goals as necessary, based on new information or changing circumstances. Remain flexible and open to revisions.

Write a goal in MindForger: choose menu `Note/New`, and choose `S.M.A.R.T.E.R Goal` in the `Stencil` drop-down. Set its [deadline](#deadlines), and update its
[progress](#progress) as you go.


# Tools <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 26; read: 2024-02-16 16:19:18; revision: 2; modified: 2024-02-16 16:06:06; -->
MindForger tools:

* [CLI](#cli) - control MindForger using the keyboard


## CLI <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 29; read: 2024-02-16 16:19:18; revision: 12; modified: 2024-02-16 16:11:20; -->
In certain situations, it is faster to use commands to navigate around the MindForger UI instead of using a mouse. In these cases, you can use the **command line interface** (CLI), also called the **command palette**.

Activate it using <kbd>Alt-x</kbd>, or choose menu `View/Command Palette`. Then type:

| Type | To do | Example |
| --- | --- | --- |
| `?` | get help | `?` |
| any text | search the text of your Notes | `soft contact lenses` |
| `/` | find [Notebooks](GETTING_STARTED.md#notebook) | `/ find notebook by name` |
| `@` | search sites like arXiv or Wikipedia for knowledge | `@arxiv LLM` |
| `!` | run a command | `! list notebooks` |


# Cheatsheets <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 29; read: 2024-02-16 16:19:19; revision: 1; modified: 2022-02-26 08:27:46; -->
See MindForger cheatsheets:

* [Markdown cheatsheet](#markdown-cheatsheet)
* [MathJax cheatsheet](#mathjax-cheatsheet)
* [Keyboard shortcuts](#keyboard-shortcuts)
* [Semantic memory cheatsheet](SEMANTIC_MEMORY.md#semantic-memory-cheatsheet)


## Markdown cheatsheet <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 46; read: 2024-02-16 16:19:19; revision: 5; modified: 2024-02-16 16:04:07; -->
| You write | You get |
| --- | --- |
| `**bold**` | **bold** |
| `*italic*` | *italic* |
| `` `code` `` | `code` |
| `[link](https://www.mindforger.com)` | [link](https://www.mindforger.com) |
| `![text](image.png)` | image |
| `* item` or `1. item` | bullet or numbered list |
| `* [ ] task` or `* [x] task` | open or finished task |
| `> quote` | quotation |
| `---` | horizontal ruler |

See [Markdown format](#markdown-format) for more, or the complete [Markdown cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).


## MathJax cheatsheet <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 39; read: 2026-09-13 15:17:52; revision: 5; modified: 2024-02-16 16:04:01; -->
See [MathJax](#mathjax) section.


# Keyboard shortcuts <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 27; read: 2024-02-16 16:19:23; revision: 3; modified: 2024-02-16 15:49:48; -->
<!-- ... per-platform + explain how to navigate using ALT, suggest tooltips to determine shortcuts, list THE MOST IMPORTANT only here -->

You don't have to remember keyboard shortcuts:

* **menus** show the shortcut next to the menu item
* **buttons** of the editor show the shortcut when you point the mouse at them

Here are the most important ones for your system:

* [Linux](#linux-keyboard-shortcuts)
* [macOS](#macos-keyboard-shortcuts)
* [Windows](#windows-keyboard-shortcuts)


## Linux keyboard shortcuts <!-- Metadata: type: Note; tags: todo; created: 2022-03-10 08:49:39; reads: 34; read: 2024-02-16 16:19:27; revision: 5; modified: 2024-02-16 16:19:27; -->
You can open **any** menu using the keyboard: hold <kbd>Alt</kbd> and press the underlined letter of the menu, then press the underlined letter of the item:

| Shortcut | Menu |
| --- | --- |
| <kbd>Alt-b n</kbd> | `Notebook/New` |
| <kbd>Alt-b e</kbd> | `Notebook/Edit` |
| <kbd>Alt-n n</kbd> | `Note/New` |
| <kbd>Alt-n e</kbd> | `Note/Edit` |
| <kbd>Alt-k c</kbd> | `Knowledge/Scope` |

**Views**:

| Shortcut | What it does |
| --- | --- |
| <kbd>Ctrl-Shift-o</kbd> | list of Notebooks |
| <kbd>Ctrl-Shift-s</kbd> | Notebook shelves |
| <kbd>Ctrl-Shift-h</kbd> | home Notebook |
| <kbd>Ctrl-Shift-r</kbd> | recent Notes |
| <kbd>Ctrl-Shift-e</kbd> | Organizers |
| <kbd>Ctrl-Shift-k</kbd> | knowledge graph navigator |
| <kbd>Alt-x</kbd> | command palette |
| <kbd>F11</kbd> | fullscreen |

**Find**:

| Shortcut | What it does |
| --- | --- |
| <kbd>Ctrl-Shift-f</kbd> | full-text search |
| <kbd>Ctrl-Shift-b</kbd> | find Notebook by name |
| <kbd>Ctrl-Shift-n</kbd> | find Note by name |
| <kbd>Ctrl-Shift-x</kbd> | find Notebook by tags |
| <kbd>Ctrl-Shift-a</kbd> | find Note by tags |

**Note**:

| Shortcut | What it does |
| --- | --- |
| <kbd>Ctrl-e</kbd> | edit the Note |
| <kbd>Ctrl-x</kbd> | edit the Note in an external editor |
| <kbd>Ctrl-Up</kbd> <kbd>Ctrl-Down</kbd> | move the Note up or down |
| <kbd>Ctrl-Left</kbd> <kbd>Ctrl-Right</kbd> | promote or demote the Note |
| <kbd>Del</kbd> | delete the Note with its child Notes |

**Editor**:

| Shortcut | What it does |
| --- | --- |
| <kbd>Alt-Left</kbd> | save the Note and leave the editor |
| <kbd>Ctrl-s</kbd> | save the Note and continue |
| <kbd>Ctrl-g</kbd> | leave the editor without saving |
| <kbd>Alt-Enter</kbd> | properties |
| <kbd>Ctrl-Shift-p</kbd> | live preview |
| <kbd>Ctrl-l</kbd> | complete a link |
| <kbd>Ctrl-/</kbd> | Wingman |


## macOS keyboard shortcuts <!-- Metadata: type: Note; tags: todo; created: 2022-03-10 08:50:13; reads: 36; read: 2024-02-16 16:19:31; revision: 4; modified: 2024-02-16 16:19:31; -->
**Views**:

| Shortcut | What it does |
| --- | --- |
| <kbd>⌘-Shift-o</kbd> | list of Notebooks |
| <kbd>⌘-Shift-s</kbd> | Notebook shelves |
| <kbd>⌘-Shift-h</kbd> | home Notebook |
| <kbd>⌘-Shift-r</kbd> | recent Notes |
| <kbd>⌘-Shift-e</kbd> | Organizers |
| <kbd>⌘-Shift-k</kbd> | knowledge graph navigator |

**Find**:

| Shortcut | What it does |
| --- | --- |
| <kbd>⌘-f</kbd> | full-text search |
| <kbd>⌘-Shift-b</kbd> | find Notebook by name |
| <kbd>⌘-Shift-n</kbd> | find Note by name |
| <kbd>⌘-Shift-x</kbd> | find Notebook by tags |
| <kbd>⌘-Shift-a</kbd> | find Note by tags |

**Notebook and Note**:

| Shortcut | What it does |
| --- | --- |
| <kbd>⌘-b</kbd> | new Notebook |
| <kbd>⌘-n</kbd> | new Note |
| <kbd>⌘-e</kbd> | edit the Note |
| <kbd>⌘-Up</kbd> <kbd>⌘-Down</kbd> | move the Note up or down |
| <kbd>⌘-Left</kbd> <kbd>⌘-Right</kbd> | promote or demote the Note |
| <kbd>⌘-d</kbd> | delete the Note with its child Notes |

**Editor**:

| Shortcut | What it does |
| --- | --- |
| <kbd>⌘-d</kbd> | save the Note and leave the editor |
| <kbd>⌘-s</kbd> | save the Note and continue |
| <kbd>⌘-g</kbd> | leave the editor without saving |
| <kbd>⌘-Enter</kbd> | properties |
| <kbd>⌘-Shift-p</kbd> | live preview |
| <kbd>⌘-l</kbd> | complete a link |
| <kbd>⌘-k</kbd> | insert a link |
| <kbd>⌘-m</kbd> | insert an image |
| <kbd>⌘-/</kbd> | Wingman |

⚠ <kbd>⌘-d</kbd> **deletes** the Note when you are viewing it, and **saves** it when you are editing it.


## Windows keyboard shortcuts <!-- Metadata: type: Note; tags: todo; created: 2022-03-10 08:50:29; reads: 32; read: 2024-02-16 16:19:34; revision: 4; modified: 2024-02-16 16:19:34; -->
Keyboard shortcuts on Windows are the **same** as [on Linux](#linux-keyboard-shortcuts).


# Command line and man <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 23; read: 2024-02-16 16:19:35; revision: 1; modified: 2022-02-26 08:27:46; -->
For information on MindForger command line options read the manual page (Linux):

```shell
man mindforger
```

Or show the help:

```shell
$ mindforger --help

Usage: mindforger [options] [<directory>|<file>]
Thinking notebook.

Options:
  -t, --theme <theme>            Use 'dark', 'light' or other GUI <theme>.
  -c, --config-file-path <file>  Load configuration from given <file>.
  -v, --version                  Displays version information.
  -h, --help                     Displays this help.

Arguments:
  [<directory>|<file>]           MindForger workspace or directory/file with
                                 Markdown(s) to open
```

For example, open a workspace with the dark theme:

```shell
mindforger --theme dark ~/my-workspace
```


# Library <!-- Metadata: type: Note; created: 2022-02-26 08:27:46; reads: 26; read: 2024-02-16 16:19:35; revision: 6; modified: 2024-02-16 15:52:41; -->
![i](USER_DOCUMENTATION.library-add.png)

<!--- example content, how to open it, link it from MD sections at the beginning of doc - list it here, awesome-markdown-repositories/ update and copy paste here, link and encourage to suggest -->

A **library** is a directory with your PDF documents. MindForger creates a [Notebook](GETTING_STARTED.md#notebook) for every document in it, so that you can write
Notes about the document, tag it and find it. Documents stay where they are.

Create a library:

1. open menu `Knowledge/Library/New library`
1. choose the directory with your documents
1. click <kbd>Create Library and Index Documents</kbd>

Keep it up to date using menu `Knowledge/Library`:

| Choose | When |
| --- | --- |
| `Update library` | you added new documents to the directory |
| `Find orphans` | you moved or deleted documents - Notebooks without a document get the tag `library-orphan-document` |
| `Deprecate orphans` | you want to move such Notebooks to [Limbo](#limbo) |
| `Delete library` | you don't need the library anymore |

⚠ `Delete library` deletes Notebooks of the library **permanently**, including what you wrote there. They do **not** go to Limbo. Your documents are
not touched.
