# nvim-config

This is my neovim configuration. I have tailored it to be very featureful (LSP, debugging, git integration, some additional text objects and motions, etc) but not too bloated otherwise. Here are the overall features

- Instead of using a package manager, I have cloned the plugins directly into `pack/plugins/start`. This is fine for me as I find plugins tend to change their APIs too often, and so I like to pin their versions as well as the neovim version so I do not have to constantly think about maintaining this config.
- No DAP integration, instead I use [brk.nvim](https://codeberg.org/kafva/brk.nvim) which simply creates a file such as a `.gdbinit` describing the breakpoints placed in the editor. This avoids having to install many plugins to reimplement all the features of debuggers (assembly view, watch window, memory view, etc).
- Completion does not use tab or shift+tab, nor does it have a delay when typing. I find this to be a bit of a relic from other GUI editors which requires me to stop and wait to see completion, as well as often causing me to get a completion when I meant to type a tab, or sometimes vice versa.
- Gitsigns + deltaview, so that lines which are changed in git are marked in the gutter (via gitsigns) and the actual git diff is also quickly view-able with a keybind (via deltaview). Also, there are some keybinds for interactively staging and unstaging hunks. Everything else I find is easier done from git commandline.
- Some plugins which are just for style, mostly for visual clarity:
  - `rainbow-delimiters.nvim`, so matching parentheses show a matching color.
  - `indent_blankline.nvim` to show a line connected the currently selected indented block, matching colors with any braces colored by `rainbow-delimiters`
  - `neoscroll.nvim`, (smooth scrolling) to help lessen how often jumping from place to place causes me to lose my sense of direction within the file or codebase.
  - `base16-nvim` for some color schemes
  - `todo-comments` which just nicely highlights comments containing WARN, TODO, HACK
  - `mini.icons`, which are used by the mini.files file explorer and telescope.

## A strong opinion

I am a bit apalled by how long it took me to figure out what a good editor would feel like, and I think this really has a lot to do with the conversation and plugin development being really focused on features (debugger, git integration, etc.) and comparison with the featureset of mainstream editors like vscode or proprietary IDEs. Given that, here are some things this config *doesn't* have and why:
- A plugin manager (reasons mentioned)
- Delay when asking for autocomplete (reasons mentioned)
- Debugger integration (reasons mentioned)
- A bufferline/tab bar. I think these are quite nice when you only have a few files open, but as soon as the tab bar fills up it becomes a UX nightmare. Next/Prev actions and a search seem to work in all the scenarios I need, though it is a bit less new user friendly of course.
- A dashboard. These are just extra, I don't really get the appeal. Code looks cooler than these anyways.
- Lazy loading. I want (and shouldn't everyone want?) everything except LSP and treesitter to be on in every file anyways, so they should all be loaded at startup. It seems to me that, if your neovim lags while loading due to all your plugins, you have already screwed up. Plugin loading shouldn't need to be asynchronous unless the plugin's loading time is a function of buffer length or project size.

## Plugins installed by lines of lua code (for both implementation and tests)

I keep this list just to be aware of how much stuff has accumulated in the dependencies of this config, and to judge whether the size of a plugin is really worth the features that I actually use. "not including tests" excludes `test/`, `tests/`, `spec/`, `testdata/`, `fixtures/`. Collected with `nix shell nixpkgs#cloc -c cloc --include-lang=Lua <plugin dir>`

```txt
rainbow-delimiters.nvim         53,476 lines (but  1,547 when not including tests)
none-ls.nvim                    20,825 lines (but 13,646 when not including tests)
trailblazer.nvim                17,607 lines (but  2,817 when not including tests)
telescope.nvim                  16,393 lines (but 14,306 when not including tests)
nvim-colorizer.lua              15,201 lines (but  6,444 when not including tests)
plenary.nvim                    14,074 lines (but 10,382 when not including tests)
gitsigns.nvim                   11,489 lines (but  8,483 when not including tests)
deltaview.nvim                  10,965 lines (but  2,994 when not including tests)
nvim-cmp                         7,429 lines
nvim-treesitter                  6,929 lines (but  4,488 when not including tests)
nvim-surround                    3,605 lines (but  1,576 when not including tests)
indent-blankline.nvim            3,499 lines
base16-nvim                      3,192 lines
leap.nvim                        2,294 lines
substitute.nvim                  1,814 lines (but    740 when not including tests)
nvim-treesitter-textobjects      1,708 lines (but  1,463 when not including tests)
mini.icons                       1,548 lines
mini.files                       1,513 lines
brk.nvim                         1,424 lines (but  1,037 when not including tests)
portal.nvim                      1,391 lines (but  1,104 when not including tests)
neoscroll.nvim                   1,248 lines (but    729 when not including tests)
mini.bracketed                     992 lines
todo-comments.nvim                 912 lines
mini.ai                            911 lines
nvim-various-textobjs              816 lines
nvim-spider                        751 lines
cmp-buffer                         381 lines
telescope-fzf-native.nvim          343 lines (but    244 when not including tests)
mini.comment                       240 lines
cmp-nvim-lsp                       228 lines
cmp-path                           196 lines
cmp-cmdline                        190 lines
mini.move                          181 lines
```

## TODO

- [ ] in markdown documents, if a line starts with `if` or `for`, the next line will be indented. gotta look into why that is
- [ ] make it so that after pressing ESC while looking at a diff in deltaview, there is a button to go back to the previous diff view. right now I just have `<Leader>vv` which only displays the diff for the unstaged changes, which doesn't work if the diff I was just looking at was for a specific commit. another option here would be for the diff to be open-able from the `:DeltaMenu` from which it was originally opened, which I leave open at the bottom of my editor
- [ ] make nvim-spider and nvim-various-textobjs consistent with the subword motion. I have `iM` and `aM` text objects from nvim-various-textobjs, but the motions `Mw`, `Me`, `Mb`, `Mge` are all from nvim-spider. one small behavioral difference is that using nvim-spider to  jump around, `abc123` is considered two subwords, but deleting it with `diM` would result in deleting the entire thing, since nvim-various-textobjs considers that one subword.
- [ ] set up dot repeat for leap, probably do a small lua reimplementation of tpope/vim-repeat
- [ ] finish packaging clangd with zig so it can be distributed statically for use on any linux system
- [ ] Figure out mini.files bookmarking
- [ ] test what happens if you open a file which was changed in git but the only thing changed was permissions with deltaview, I think this may still crash

Performance improvements:

- [ ] fix mini.files briefly freezing whenever hovering a big file and showing a preview. ideally previews would be asynchronous. I think unfortunately the creator of mini.files really doesnt want to add tons of new features, debouncing or asynchronous behavior, so this probably requires forking mini.files...
- [ ] fix telescope lagging when loading the git files picker (I only notice this on my PC, haven't been able to reproduce it since...)

## Keybinds / actions and navigation

The `{ n }` indicates the mode in which the binding is relevant. `n` is normal, `i` is insert mode, `x` is visual selection, and `o` is "operator pending" ie. in the middle of a command, typing a motion.

```txt
<Leader>: Spacebar

{ n }: z                Leap to any visible location
{ n }: rr               Leap to (visit) any visible location, entering visual mode, then jumping back after changing modes. So replacing a letter with the normal r motion does not work.
{ x, o }: z             Leap to anywhere in the focused window
{ n }: <Leader>o        Portal backwards
{ n }: <Leader>i        Portal forwards
{ n }: <Leader>f        Open file explorer and renaming tool and editor popup, mini.files
{ n }: <Leader>g        Open a picker for files tracked by git, not including submodules
{ n }: <Leader>h        Open a picker for lines with LSP diagnostics reported
{ n }: <Leader>j        Open a picker show all buffers other than the currently active one, sorted by most recently used
{ n }: <Leader>m        Open a picker for matches to a search term for any files in the CWD which are not in hidden or ignored directories
{ n }: <Leader>k        Open a picker for all defined user commands
{ n }: <Leader>n        Open a picker for files with pending changes in git

Replace text (provided by substitute.nvim):

{ n }: <Leader>s        Follow this with two motions: one to select a range of text, and another to select something on each line of the selection from the first motion. Each line will have its selected item substituted by the contents of the main register. For example `<Leader>sip2w` will select the current paragraph (`ip`) and then the second word (`2w`) on each line.
{ x }: <Leader>s        Follow this with a motion and it will apply that motion to each line containing visually selected text, and replace the selected text on each line with the contents of the main register.
{ n }: <Leader>ss       TODO: what does this actually do... I need to test it

Move text:

{ n }: <Leader>a        Swap function parameter under cursor with the next parameter (treesitter-text-objects)
{ n }: <Leader>A        Swap function parameter under cursor with the previous parameter (treesitter-text-objects)
{ x }: Alt + {h,j,k,l}  Move visually selected text left/right/up/down by one unit

Trailblazer navigation:

{ n }: <Leader>tm       Place a trail mark at the cursor's location
{ n }: <Leader>tb       Teleport back to the previous trail mark and pop it off the stack
{ n }: <Leader>tj       Jump back by one mark without removing it from the stack
{ n }: <Leader>tk       Jump forward by one mark without removing it from the stack
{ n }: <Leader>tl       Toggle a window with a list of trail marks

Buffer management:

{ n }: Shift + x        Close the current buffer
{ n }: Shift + k        Move to the next buffer
{ n }: Shift + j        Move to the previous buffer

TODO: probably assign buffers to keybinds when opening similar to window manager workspaces, arbitrary order is a bit weird to get a sense of direction for. The buffer switcher popup can help with this a little by sorting chronologically.

Window management:

{ n, x }: Ctrl + j        Move the cursor half a page down without scrolling the view
{ n, x }: Ctrl + k        Move the cursor half a page up without scrolling the view
{ n }: <Leader>w          Enter window resize mode where hjkl resizes the current window, press Esc or try to do any other action 
{ n }: Ctrl + w {h,j,k,l} Regular vim keybind for moving the cursor to an adjacent window

Debugging:
(These keybinds only have the effect of generating a .gdbinit in the project directory, this config does not include DAP support).

{ n }: <Leader>b    Toggle breakpoint
{ n }: <Leader>dc   Toggle conditional breakpoint
{ n }: <Leader>ds   Toggle symbol breakpoint
{ n }: <Leader>dl   List all breakpoints
{ n }: <Leader>dC   Delete all breakpoints

Language server operations (pretty much neovim defaults):

{ n }: gd           Go to the definition of the symbol under the cursor
{ n }: gD           Go to the declaration of the symbol under the cursor
{ n }: gh           Show hover documentation for the symbol under the cursor
{ n }: gri          Go to implementation of symbol under cursor (the meaning of this seems to vary based on the LSP implementation).
{ n }: grr          Show references to symbol under cursor
{ n }: grt          Go to the definition of the type of the symbol under the cursor
{ n }: grn          Rename symbol under cursor
{ n }: gra          Same as :Action
{ x }: gra          Show code actions for the selection
{ n }: :Action      Show all code actions on current line
{ n }: g0           Show all LSP symbols in the current document
{ n, i }: Ctrl + S  Show signature help in a floating popup
{ n }: <Leader>u    Format the current buffer, if there is an attached language server that can do that

Completion

{ i }: <C-Space>    Ask for completions at the cursor
{ i }: <C-j>        Highlight the next entry
{ i }: <C-k>        Highlight the previous entry
{ i }: <C-y>        Accept the highlighted entry, or the top one if none is highlighted
{ i }: <C-e>        Dismiss the popup
{ i }: <C-b>        Scroll the documentation window up
{ i }: <C-f>        Scroll the documentation window down

Diffview plugin keybinds:

{ n }:    <Leader>vv       Toggle git diff view, useful for observing git diff without leaving the editor. Shows the diff caused by the current staged and unstaged changes.
{ n }:    <Leader>va       Show a diff view of all the currently changed files in one megabuffer
{ n }:    <Leader>vm       Toggle git diff view against the main/master branch
{ n }:    <Leader>vc       Open a picker with the last 50 commits on the current branch. Selecting one opens a quickfix review for it, like <Leader>vq
{ n }:    <Leader>vq       Quickfix review for the current unstaged changes, use ]q / [q to step through changed files. Similar to <Leader>n
{ n }:    <Leader>vf       Pick from commits that affect the current file and then show the relevant hunks from that commit
{ n }:    <Leader>vl       Pick from commits affecting the current line (git log -L), then show any hunks from that commit affecting the current buffer. Unfortunately deltaview does not support limiting the diff to a line range
{ n, x }: <Leader>vs       Toggle whether hunk(s) under cursor is already staged
{ n }:    <Leader>vS       Stage the current file
{ n }:    <Leader>vU       Unstage the current file
{ n }:    <Leader>vH       Pick from all commits, then pick from a file, then show deltaview for the changes to that file for that commit

mini.files file explorer popup navigation (starts out in search mode initially, but its been a bit customized to be a fuzzy search):

{ n, i, x }: Ctrl + j   Move to the next entry
{ n, i, x }: Ctrl + k   Move to the previous entry
{ n }: Ctrl + n         Next fuzzy search result (only works while fuzzy search is active)
{ n }: Ctrl + p         Previous fuzzy search result (only works while fuzzy search is active)
{ n, i, x }: Ctrl + l   Go into the selected folder, otherwise open it if it's a file
{ n, i, x }: Ctrl + h   Go out of the current folder
{ n }: /                Start custom fuzzy search for the current directory
{ n }: <Esc>            Stop the search mode, same as for normal search in vim
{ n }: zh               Toggle showing hidden files
{ n }: <CR>             Go into the selected folder, otherwise open it if it's a file
{ n }: L                Go into the selected folder, otherwise open it if it's a file
{ n }: l                Go into the selected folder, if it is a folder
{ n }: h                Go out of the current folder
{ n }: =                Synchronize (make the actual filesystem reflect any edits made to the mini.files buffer)

Misc:

{ n, x }: Ctrl + n  Next search result (like n)
{ n, x }: Ctrl + p  Previous search result (like N)
{ n }: <Leader>pa   Copy absolute path to current buffer to "+ register
{ n }: <Leader>l    Toggle language servers for the current buffer and remove all diagnostics

```

## Commands

```txt
Provided by substitute.nvim

{ n }: s            Substitute text object with register
{ n }: ss           Substitute current line with register
{ x }: s            Substitute visually selected text with register
{ n }: sx           Exchange text object with the previous target of exchange if one exists, otherwise store text object as target
{ n }: sxx          Exchange current line with the previous target of exchange if one exists, otherwise store line as target
{ x }: X            Exchange visually selected text with the previous target of exchange if one exists, otherwise store visually selected text as the target
{ n }: sxc          Clear/reset current exchange target
{ n }: <Esc>        Clear/reset current exchange target

Provided by surround.nvim

{ n }: ys           Follow with a motion and then a character to surround the text selected by the motion with instances of the character (quotes, braces, etc).
{ n }: ds           Follow with a character to delete a surrounding pair of those characters
{ n }: cs           Follow with two characters to replace a surrounding pair of the first character with a pair of the second.

{ n }: gcc          Comment out the current line
{ n, x}: gc         Comment out either visual select or the text object (for example `gcip` to comment out the current paragraph)

```

## Motions

```txt
ae                          Entire current buffer
{a,i}M                      Subword (like word except it respects separate words in camelCase or snake_case or kebab-case etc.)
{a,i}i                      The scope which is always visually highlighted by indent-blankline

Provided by mini.ai (all support being prefixed by count, ie. 2i} to select within the second set of two nested brace sets):

{a,i}{\},\{,),(,[,],>,<}    Around (a) surrounding braces of a specific type, or inside (i) the braces.
{a,i}b                      Around or inside any type of bracket
{a,i}{",',`}                Around or inside a set of quotations of a particular type
{a,i}q                      Around or inside any type of quote
{a,i}?                      Around or inside an arbitrary pair of characters, the user will be prompted to type what they want
{a,i}t                      Around or inside a pair of HTML or XML style tags
{a,i}f                      Around or inside a function call. Inside means just the arguments, around means including the function name and call braces.
{a,i}a                      Around or inside a function call argument.
{a,i}n                      Around or inside next text object (TODO: how does this work?)
{a,i}l                      Around or inside last (previous) text object (TODO: how does this work?)

g[                          Go to next (TODO: what is this?)
g]                          Go to prev (TODO: what is this?)

Provided by mini.comment:

ic                          The hovered comment (for example there is `dic`, `vic`, and `cic` to delete, select, and change respectively)

TODO: Migrate objects provided by ae and treesittertext-objects to mini.ai custom text objects. This would consolidate things into one dependency, and mini.ai does not support changing the letters used for the builtin text objects afaict.

Provided by treesitter-text-objects:

{a,i}m                      Select around or inside current function (m for method)
{a,i}r                      Select around or inside current class (r just wasn't taken... maybe r for "record"?)

{],[}m                      Go to next or previous function, respectively.
{],[}r                      Go to next or previous struct/class, respectively.
{],[}a                      Go to next or previous function call parameter, respectively.

Provided by mini.bracketed (supports going to first/last with the capital letter is used):

{],[}i                      Go to next or previous indent
{],[}d                      Go to next or previous diagnostic
{],[}x                      Go to next or previous version control conflict
{],[}c                      Go to next or previous comment

Provided by nvim-spider (replacing builtin motions):

{ n, x, o }: Mw             Go to the start of the next subword (subword == word but treats capital letters and underscores as word separators)
{ n, x, o }: Me             Go to the end of the next subword
{ n, x, o }: Mb             Go to the start of the previous subword
{ n, x, o }: Mge            Go to the end of the previous subword

Provided by (and for) leap.nvim:

{],[}w                      Go to next or previous instance of the last leap pattern
at                          Around remote textobject, for example yatp{leap} will yank around a paragraph selected by a leap operation.
it                          Inside remote textobject, for example yitw{leap} will yank inside a word selected by a leap operation.

Custom, provided by gitsigns:

{],[}h                      Go to next or previous hunk in current buffer

Shorthand for all the next/prev keybinds:

{ n, o }: Alt + <letter>            Same as ]<letter> (go to next thing)
{ n, o }: Alt + Shift + <letter>    Same as [<letter> (go to previous thing)
```
