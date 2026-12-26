+++
title = 'The page editor'
weight = 180
description = "Change a page as code or in the visual editor, and keep your own blocks."
+++

A click on a page of a scenario opens the editor. It shows the page in three ways:

| | |
|---|---|
| **Design** | The page itself. Click something to select it, type in it, drag it, or change its colours, sizes, link, picture or name beside it. |
| **Code** | The HTML of the page and all its other files: styles, scripts, pictures and whatever else came with it. The place that was selected in Design is selected here, too. |
| **Preview** | Walk through the saved pages as somebody would see them. Opening it saves the page first. |

A change in Design changes only the element it is about; everything else stays as it was written. Where a page is
written in a way that Design cannot change safely, it says so. Then use Code.

## In Code

The list on the left has every file of the page or the email. Under "The page" it names the styles and scripts that
stand in the HTML itself: a click goes to their line.

- **Styles, scripts and other texts** can be changed. Undo works for each file on its own, and **Save** saves all of
  them together with the page. "not saved" stands beside those that wait for it.
- **Pictures** are shown. Drawings (`.svg`) are texts, too. Fonts, films and other files can be downloaded.
- **New file** makes an empty file with styles (`.css`) or a script (`.js`), and the page uses it from then on.
- **"The page does not use this file"** stands above styles and scripts that no part of the page asks for, for example
  because the import took a script out. **Use it on the page** puts it in.

Scripts run in Preview and for the people who open the page, but never in Design.

## In Design

- **Type:** double-click a text. Enter begins a new paragraph, Shift+Enter a new line. The bar above the text makes
  selected words bold, italic, underlined or a link. Click somewhere else or press Escape when you are done. You can go
  on typing while SIPHON saves. Fields that stand in a text stay when you type over the words around them.
- **Move:** drag an element to another place. The line shows where it goes. Where something cannot stand, for example a
  form inside another form, there is no line.
- **Size:** drag the small squares at the edges of the selected element, or fill in Width and Height under **Style**.
- **Blocks,** on the left, are new texts, pictures, columns, fields and so on. Click one to put it behind what is
  selected, or drag it to its place. Under **Ready-made** are whole parts, such as a card, a question, a scale and a
  sign-in form, and in emails a button, a notice and a signature. They take on the look of the page, use the
  company's colour and logo, and those for emails also work in Outlook. A question comes in front of the button
  when a form is selected. Under **Your own** are the parts that you kept (see below).
- **Layers** show what stands in what. Select, drag and fold there what is hard to hit on the page.
- **Several at once:** hold Shift while you click or press an arrow key. What you change under
  **Style** then counts for all of them. A field is empty when they differ.
- **Desktop, Tablet, Phone** or your own number of pixels is the width the page is shown in. It changes nothing on the
  page.

The bar at the selected element moves it, copies it, puts it into a box, keeps it as a block and removes it. If the bar hides something,
click the name in the bar: that selects what is under it.

| | |
|---|---|
| Arrow keys | The element before, after, inside or around |
| Shift+arrow keys | Select one more, or one less on the way back |
| Enter | Type in the selected text |
| Escape | Stop typing, or select what is around |
| Tab | Stop typing and go to the next field or link; Enter selects it |
| Alt+↑, Alt+↓ | Move it up or down |
| Ctrl+C, Ctrl+X, Ctrl+V | Copy, cut and put it in behind what is selected, also on another page |
| Ctrl+D, Delete | Copy it right behind itself, remove it |
| Ctrl+B, Ctrl+I, Ctrl+U, Ctrl+K | While typing: bold, italic, underlined, link |
| Ctrl+Z, Ctrl+Shift+Z, Ctrl+S | Back, forward, save |

## Blocks of your own

Select a part of a page or an email and choose **Keep as a block** in the bar. It then stands under **Your own** in all
pages, or all emails, of this company. Blocks that a library editor keeps in a scenario of the library are there for all
companies. The dots beside a block rename or remove it; pages that have it keep it.

A block has its look and its pictures with it, whatever the other page looks like. That also counts for the mouse and for
phones. Fonts and the colour of texts come from the other page, unless the block says something about them. Its pictures
become files of that page. When a file with the same name is there already, those of the block go into a folder with
its name. A list item or a table row can be dragged only into a list or a table.

Some things stay behind: web fonts, animations, and what depends on elements around the block. When a rule is too
complicated to come along, SIPHON names it as soon as the block is kept. The other page still has a say where its styles
use `!important`, or put something in front of or behind elements (`::before`).

While you type, a block that is still on its way waits. Then it goes to the place where you let go of it. A block can
have 200 KB of HTML, and a company 100 blocks, those for pages and for emails together.

## How it looks

Beside the page there are three tabs: **Element** is what stands in the selected element, **Style** is how it looks, and
**Page** has the colours and fonts of the whole page.

Under **Style** you choose first what a change is for:

- **Applies to:** only this element, all with the same class, all of the same kind (every link, for example), or
  what a rule of the page is already about. The number behind it says how many elements that is.
- **Normal, Hover, Focus:** how it looks usually, while the mouse is over it, and while somebody types in it. The page shows
  the selected element that way as long as you change it.
- **All, Phones:** on every screen, or only on those up to 600 pixels wide. The page is then shown as wide as a phone.
  Rules that count on tablets, too, stay as they are.

Grey text in a field is how it looks now. A number without a unit means pixels. An empty field, or **As before**, takes
away what was set there. If something else counts more than your value, the field names it; click that to change it there.

**Copy style** and **Paste style** give the colours, text, border, corners and shadow of one element to others, also for the
mouse, for typing and on phones. Size and place stay.

Under **Page** a colour or font changes everywhere at once. The building beside a colour takes the company's colour
instead, so that the page fits whichever company uses it. Files with styles cannot do that; there it stays, and SIPHON
says so.

Changes also reach the page's own files with styles. Undo takes them back together, and Save stores both. For only one
element on hover or on phones, SIPHON gives it a class such as `look-1` and writes a rule for that.

Rules that only count under a condition SIPHON cannot check, such as `@container`, are left alone; change them in Code. When
a file with styles cannot be read, the panel names it, because what it says is not known then.

In emails, Style offers what mail programs understand and writes it into the element itself.

When a page can only be looked at, SIPHON says why and what to do about it.

When somebody else saved the page meanwhile, SIPHON says so and overwrites nothing. That also counts for files and
for importing a page again. When somebody replaced a file with styles that you changed, everything else is saved, and you
choose whether to load the newer version. Undo brings your text back.
