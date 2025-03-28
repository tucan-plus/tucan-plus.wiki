# Extract information from HTML

To extract information from HTML the `html_extractor::html!` macro needs to be used. It supports roughly normal html syntax but you need to quote text and you need to close all tags, even void elements. An example looks the following way:

```rust
html_extractor::html! {
    <script type="text/javascript">
    </script>
    <title>
        "Technische Universität Darmstadt"
    </title>
    <meta http-equiv="X-UA-Compatible" content="IE=EmulateIE9"></meta>
    <link href="/css/colors.css" rel="stylesheet" type="text/css"></link>
};
```

The there is functionality to extract information out of the HTML. The most basic thing is to extract text content or attribute value content:

```rust
html_extractor::html! {
    <a class=_class href=aktuell_url>
        aktuell_title
    </a>
}
```

You can the access these values in the scope after the macro invocation.