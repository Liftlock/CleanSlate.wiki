# Commenting Syntax
**Currently CleanSlate supports the following Markdown Syntax:**

> Example-Code <br>
> Summary <br>
> Param <br>
> Returns <br>

**The syntax above should be formatted like this:**
<br> **Inline tags are supported**

<br>**`Example-Code`**
```
///<example>
///This line would be where you place an explanation of the code tag.
///<code>
///This line is where you'd place your code.
///</code>
///</example>
```

<br>**`Summary`**
```
///<summary>
///This is how a summary tag should be set up.
///</summary>
```

<br>**`Param`**
```
///<param name="paramtag">
///This is how a parameter tag should be set up.
///</param>
```

<br>**`Returns`**
```
///<returns>Explains what the function/method returns.<returns>
```

---
# Suggestions

We suggest using a VSCode extension named, C# XML Documentation Comments created by Keisuke Kato, whose source can be found [here](https://github.com/k--kato/vscode-docomment). This extension helps you easily create XML style comments with a few strokes of your keyboard.

For best results, a full comment block would look something along the lines of:
```
/// <summary>
/// Description of what this method accomplishes, and any information regarding it.
/// </summary>
/// <param name="x"> Description of the parameter </param>
/// <param name="y"> Description of the parameter </param>
/// <returns> Description of the return value </returns>
/// <example>
/// Talk about the code block
/// <code>
/// Insert code block here
/// </code>
/// </example>
```