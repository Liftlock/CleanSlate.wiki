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
///<returns>Returns zero<returns>
///function returnSomething() {
///    return 0;
/// }
```