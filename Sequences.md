### Start denops server

```mermaid
sequenceDiagram
participant vim as Vim
participant denopsvim as denops (Vim)
participant denopsdeno as denops (Deno)
vim -->> denopsvim: Notify VimEnter
denopsvim ->> denopsdeno: Start Denops server
denopsdeno ->> denopsdeno: Listen for available local TCP address
denopsdeno ->> denopsvim: Tell local TCP address through stdout
denopsvim -->> vim: Notify User DenopsProcessListen:{addr}
```
