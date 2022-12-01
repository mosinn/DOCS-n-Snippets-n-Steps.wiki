# Code Inspection for Code Views for Self/Others, easy way out of an actually committed feature/branch?
![image](https://user-images.githubusercontent.com/31125085/205056255-a6dd46dd-2c28-48f0-9729-a8d6023688b8.png)

* set keymap to classic or eclipse.
* set dark theme.
* install presentation assistant, spring assistant, ace jump.
* alt+ number focuses that tab.
* sh+ctr+t opens OR creates a junit.
* git annotations give line history.
* LIVE TEMPLATES psvm sout iter .
* ctrl+E recent files OR any editor windows.
* ctrl+shift+alt+N - directlyOpen method name from anywhere.
* in search ALL, prefix of / gives IDE commands available.
* keymap, search for something, reassign a abbreviation of what you use most.
* ctrl+sp gives basic completion, ctrl+sp+shift gives smart completion  eg inside if (something.) , that will only suggest boolean returning auto completion.
* If we have a JSON or SQL string variable, its hard to read/edit, use ALT+Enter> Language Injection, to let it be more readable
* ctrl+V NOOO ctrl+shift+V (clipboard history)
* multiple cursors for xml tags - shift+alt+mouse
* alt+enter code rewrite suggestion
* java 12 has beautiful switch expressions instead of that ladder
* variable data flow analysis - ctrl+shift+P+P
* ctrl+kommit , in dialog watch icon remembers various commit messages used previously
* DEBUG, in evaluate expression dialog, there is "view as" > "create" which lets us see an Object added to watch which normally displays its hash, instead, we can introspect an set a specific property directly from watch tab
* 

# Auto ignored POMS when importing a Module ?
* In Settings > Build, Execution, Deployment > Build Tools > Maven > Ignored Files
* In above, sometimes due to weird behaviour of importing a fresh checkout unknown git repo, even for first time, is not Java detected
* Go to above setting and see if POMs are ignored soon after import and uncheck them to resolve issue
* Restart IDE with Invalidate Caches