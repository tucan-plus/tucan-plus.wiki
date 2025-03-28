# Extract information from HTML

In general the HTML that is parsed should mostly match the parsed HTML from browsers meaning that errors in HTML are fixed using HTML recovery rules. As TUCaN has invalid HTML at several places, this means the source code does not exactly match the parsed code. For example, tables usually miss a `<tbody>` element which is added in the HTML recovery.
HTML comments are fully ignored and whitespace only text is also ignored. Text nodes are always trimmed of their surrounding whitespace.

## Basics

To extract information from HTML the `html_extractor::html!` macro needs to be used. It supports roughly normal html syntax but you need to quote text and you need to close all tags, even void elements. An example looks the following way:

```rust
let document = parse_document(&content);
let html_handler = Root::new(document.root());
let html_handler = html_handler.document_start();
let html_handler = html_handler.doctype();
html_extractor::html! {
    <html xmlns="http://www.w3.org/1999/xhtml" xml:lang="de" lang="de">
        <head>
            <script type="text/javascript">
            </script>
            <title>
                "Technische Universität Darmstadt"
            </title>
            <meta http-equiv="X-UA-Compatible" content="IE=EmulateIE9"></meta>
            <link href="/css/colors.css" rel="stylesheet" type="text/css"></link>
};
```

## Variables

Then there is functionality to extract information out of the HTML. The most basic thing is to extract text content or attribute value content:

```rust
html_extractor::html! {
    <a class=_class href=aktuell_url>
        aktuell_title
    </a>
}
```

You can the access these values in the scope after the macro invocation.

## Loops

Often, there is some repeating content, for example:

```rust
html_extractor::html! {
    <ul class="nav depth_3 linkItemContainer">
        let archiv_links = while html_handler.peek().is_some() {
            <li class="intern depth_3 linkItem " title=title id=_linkclass>
                <a class=_linkclass href=url>
                    text
                </a>
            </li>
        } => (title, url, text);
    </ul>
}
```

This will then collect the expression results after the `=>` in a `Vec` bound to the `archiv_links` identifier in this example. The condition `html_handler.peek().is_some()` checks if there are remaining child elements.

## Conditionals

Conditional content is also possible, see:
```rust
html_extractor::html! {
    let registered = if html_handler.peek().unwrap().value().as_element().unwrap().attr("class").unwrap() == "tbsubhead" {
        <tr class="tbsubhead">
            <td colspan="3">
                "Sie sind angemeldet!"
            </td>
        </tr>
    } => ();
}
```

This will then store the expression after `=>` in an `Option` bound to the `registered` identifier in this example. The condition checks for the `class` attribute of the next element to be equal to `tbsubhead`.

You can also have an else branch:
```rust
html_extractor::html! {
    let sws = if html_handler.peek().unwrap().value().as_element().unwrap().name() == "input" {
        <input type="hidden" name="sws" value="0"></input>
    } => () else {
        <p>
            <b>
                "Semesterwochenstunden:"
            </b>
            sws_text
            <input type="hidden" name="sws" value=sws></input>
        </p>
    } => {
        assert_eq!(sws_text, sws);
        sws
    };
}
```
In this case the result is stored in an `Either<Left, Right>` type with the true branch in the left either part and the false branch in the right either part.

## Subextractors

You can also use subextractors within your extractor:

```rust
html_extractor::html! {
    use html_head(html_handler)?;
}
```

The subextractor must be an expression that returns the `html_handler`.

The subextractor can also return a value:

```
html_extractor::html! {
    let vv = logged_out_head(html_handler, 344);
}
```

In this case the subextractor must be an expression that returns a tuple of the `html_handler` in the first position and any value in the second position that will then be assigned to the `vv` identifier in this case.

## Arbitrary Rust code

In special cases arbitrary Rust code can be inserted into the parsing process. This should be avoided if possible.

```rust
html_extractor::html! {
    <body class="timeout">
        extern {
            let _html_handler = html_handler;
            return Err(TucanError::Timeout);
        }
    </body>
}
```