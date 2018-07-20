_A quick reference for using Markdown to create and edit wiki pages._

GitHub uses Markdown for wiki pages, which supports basic text formatting operations.

## Paragraphing

Use two newlines (have a blank line in between two blocks of text) to separate paragraphs.

```
A paragraph.

Another paragraph.
```

A paragraph.

Another paragraph.

## Headers

Place hashtags before the header text. Fewer hashtags result in larger headers. A typical header size uses two hashtags.

```
### Small header

#### Smaller header
```

### Small header

#### Smaller header

## Emphasis

Use either underscores or asterisks around text to bold and italicize text. A single underscore/asterisk italicizes,  two bolds. (It would be nice if we could stick to underscores only for italicizing, and asterisks only for bolding, for consistency purposes.)

```
_Italic_

**Bold**
```

_Italic_

**Bold**

## Lists

### Bulleted Lists

```
* A point
* Another point
* Yet another point
   * Level 2 point
      * Level 3 point

```

* A point
* Another point
* Yet another point
   * Level 2 point
      * Level 3 point

### Numbered Lists

```
1. FIRST
2. Second
3. Third
```

1. FIRST
2. Second
3. Third

## Links

### To other wiki pages

The advantage of using a wiki link is that it will appear red for nonexistent pages, and will create a blank page to edit if you click a red link while logged in.

```
[[Link Text|Article Title]]

[[Using Markdown|Using Markdown]]
```

[[Using Markdown|Using Markdown]]

### On the Internet

For external links, be sure to include the full link text.

```
[Link Text](URL)

[The FIRST website](https://www.firstinspires.org)
```

[The FIRST website](https://www.firstinspires.org)

## Adding Images

If adding images to articles, please add the images to the repository [here](https://github.com/justinyaodu/cupertino-robotics-ftc-guidebook/tree/master/images) in the appropriate folder and link to the file on GitHub.

```
![Alt Text](URL)

_Image caption_

![Aluminum channels](https://github.com/justinyaodu/cupertino-robotics-ftc-guidebook/blob/master/images/hardware/materials/aluminum/aluminum_channels.jpg)

_A variety of aluminum channels._
```

![Aluminum channels](https://github.com/justinyaodu/cupertino-robotics-ftc-guidebook/blob/master/images/hardware/materials/aluminum/aluminum_channels.jpg)

_A variety of aluminum channels._

## Using HTML

To center text or use special characters, use HTML. HTML can be inserted directly into the Markdown text.

```
This is HTML&mdash;it can be directly inserted into Markdown text.
<p align="center"> Text goes here. </p>
```

This is HTML&mdash;it can be directly inserted into Markdown text.
<p align="center"> Text goes here. </p>