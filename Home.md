# 👋 Welcome to the P2P Editor Wiki!

## 🤔 What you'll find in this Wiki?

We have the P2P Editor backlog managed as GitHub issues organized in [a Kanban project](https://github.com/CodelyTV/p2p-editor/projects/1). We even have defined some [milestones](https://github.com/CodelyTV/p2p-editor/milestones?direction=asc&sort=due_date) 😬

However, there're a lot of ideas and _moon shots_ we're thinking about while developing theis project. We don't want neither to lose these ideas on the road nor add this noise to the project backlog. Soooo…

## 🧠 Features brainstorm

### 👥 Pair programming experience

* Let other users (not only the one who has opened the session) edit source code
* Audio communication between the users connected to a session
* Video streaming of the user with the control of the code editor

### 👩‍💻 Editor improvements

* [Evaluate Monaco Editor](https://microsoft.github.io/monaco-editor/) ([Monaco GitHub](https://github.com/Microsoft/monaco-editor))
* [Language Server Protocol](https://langserver.org) (LSP) support
    * Features: [Code completion](https://microsoft.github.io/language-server-protocol/specification#textDocument_completion), [hover information](https://microsoft.github.io/language-server-protocol/specification#textDocument_hover), [rename refactor](https://microsoft.github.io/language-server-protocol/specification#textDocument_rename)…
    * [Brief intro to LSP](https://www.slideshare.net/mikaelbarbero/language-server-protocol-why-the-hype)
    * [Communication example](https://nshipster.com/language-server-protocol/)
* Code evaluation
* Other languages code evaluation

### 📂 Workspace improvements

* Multi file editor
    * Doubt: A hypercore instance per file and another one for the file system?
* Open/Save project to GitHub
    * [Theia](https://github.com/eclipse/che-theia-github-plugin): GitHub Plug-in useful for generating SSH keys
    * Doubt: As Gists (less ceremony involved) or whole repositories?

### 🎥 Code reviews

* Session replay:
    * Export all data generated during session (timed code changes, audio, ¿video?, etc.) for future session replay
* Open a session file for replay. A player will let you to navigate through the session
* While exporting a file, create a torrent file (and push to some trackers?)

## 💡 Inspiration

* [CodeHelper](https://codehelper.com/)

