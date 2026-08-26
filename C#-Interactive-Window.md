In Visual Studio there is one Interactive windows which can be used to do some basic operations without creating new projects. C# Interactive window.

This is **REPL environment**. A **read–eval–print loop (REPL)**, also termed an interactive top level or language shell, is a simple, interactive computer programming environment that takes single user inputs , evaluates them, and returns the result to the user.

* We can reference an assembly in C# interactive window:  
References can be added to the C# Interactive Window by using the #r command.  
Here is an example usage of the #r command:

```
#r "C:\\path\\to\\your\DLL\\netstandard2.0\\Newtonsoft.Json.dll"
```
* We can select some code and execute it in the interactive window

<img width="684" height="567" alt="image" src="https://github.com/user-attachments/assets/679c3d1f-a934-4da9-8dc4-7d9cbfa7815c" />

* We can also run csx file (C# Script File).  
Create one script file and save it on drive.  
<img width="624" height="185" alt="image" src="https://github.com/user-attachments/assets/a618ce0f-cd8e-479a-8089-a6485e348437" />

Once we create script file after that run following commands in C# Interactive.  
<img width="624" height="238" alt="image" src="https://github.com/user-attachments/assets/c2b65de1-b55d-4b90-98f8-39cba05ab201" />

* Navigating History

Navigate History lets you quickly cycle through your previous submissions in the Interactive Window for editing or resubmission.

Press **Alt+UpArrow** to replace the current submission with a previous submission. Use **Alt+DownArrow** cycle backwards through previous submission navigation.

* Navigating History by Prefix

Navigate History by Prefix lets you type a prefix and quickly cycle through your previous submissions in the Interactive Window that contain that prefix.

Press **Ctrl+Alt+UpArrow** to replace the current submission with a previous submission that contains the prefix. Use **Ctrl+Alt+DownArrow** cycle backwards through previous submission navigation.

* Multi-line Support

The Interactive Window supports multi-line submissions. Any incomplete statement, declaration, or expression will be treated as part of a multi-line submission. To force an expression to be evaluated, press **Ctrl+Enter** and to force a new-line, without completing the submission, press **Shift-Enter**.

You can also press **Ctrl+Enter** within a previous submission to append the previous submission to the current submission.

