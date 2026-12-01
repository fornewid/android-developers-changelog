---
title: https://developer.android.com/develop/ui/compose/text/style-text
url: https://developer.android.com/develop/ui/compose/text/style-text
source: md.txt
---

> Documentation index: https://developer.android.com/develop/ui/compose/text/llms.txt

The `Text` composable has multiple optional parameters to style its content.
Below, we've listed parameters that cover the most common use cases with text.
For all the parameters of `Text`, see the [Compose Text
source code](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/material/material/src/commonMain/kotlin/androidx/compose/material/Text.kt;l=91).

Whenever you set one of these parameters, you're applying the style to the whole
text value. If you need to apply multiple styles within the same line or
paragraphs, see the section on [multiple inline
styles](https://developer.android.com/develop/ui/compose/text/style-text#multiple-styles).

## Common text stylings

The following sections describe common ways to style your text.

### Change text color


```kotlin
@Composable
fun BlueText() {
    Text("Hello World", color = Color.Blue)
}
```

<br />

![The words](https://developer.android.com/static/develop/ui/compose/images/text-blue.png)

### Change text size


```kotlin
@Composable
fun BigText() {
    Text("Hello World", fontSize = 30.sp)
}
```

<br />

![The words](https://developer.android.com/static/develop/ui/compose/images/text-big.png)

### Make text italic

Use the `fontStyle` parameter to italicize text (or set another
[`FontStyle`](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/font/FontStyle.md.txt)).


```kotlin
@Composable
fun ItalicText() {
    Text("Hello World", fontStyle = FontStyle.Italic)
}
```

<br />

![The words](https://developer.android.com/static/develop/ui/compose/images/text-italic.png)

### Make text bold

Use the `fontWeight` parameter to bold text (or set another [`FontWeight`](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/font/FontWeight.md.txt)).


```kotlin
@Composable
fun BoldText() {
    Text("Hello World", fontWeight = FontWeight.Bold)
}
```

<br />

![The words](https://developer.android.com/static/develop/ui/compose/images/text-bold.png)

### Add shadow

The `style` parameter lets you set an object of type [`TextStyle`](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/TextStyle.md.txt)
and configure multiple parameters, for example shadow.
[`Shadow`](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Shadow.md.txt) receives a color
for the shadow, the offset, or where it is located in respect of the `Text` and
the blur radius which is how blurry it looks.


```kotlin
@Composable
fun TextShadow() {
    val offset = Offset(5.0f, 10.0f)
    Text(
        text = "Hello world!",
        style = TextStyle(
            fontSize = 24.sp,
            shadow = Shadow(
                color = Color.Blue, offset = offset, blurRadius = 3f
            )
        )
    )
}
```
![The words 'Hello world!' with a blurred blue shadow offset below and to the right.](https://developer.android.com/static/develop/ui/compose/images/components/previews/android_compose_text_shadow.png)

<br />

## Add multiple styles in text

To set different styles within the same [`Text`](https://developer.android.com/reference/kotlin/androidx/compose/material/Text.composable.md.txt#Text(androidx.compose.ui.text.AnnotatedString,androidx.compose.ui.Modifier,androidx.compose.ui.graphics.Color,androidx.compose.ui.unit.TextUnit,androidx.compose.ui.text.font.FontStyle,androidx.compose.ui.text.font.FontWeight,androidx.compose.ui.text.font.FontFamily,androidx.compose.ui.unit.TextUnit,androidx.compose.ui.text.style.TextDecoration,androidx.compose.ui.text.style.TextAlign,androidx.compose.ui.unit.TextUnit,androidx.compose.ui.text.style.TextOverflow,kotlin.Boolean,kotlin.Int,kotlin.Int,kotlin.collections.Map,kotlin.Function1,androidx.compose.ui.text.TextStyle))
composable, use an [`AnnotatedString`](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/AnnotatedString.md.txt),
a string that can be annotated with styles of arbitrary annotations.

`AnnotatedString` is a data class containing:

- A `Text` value
- A `List` of `SpanStyleRange`, equivalent to inline styling with position range within the text value
- A `List` of `ParagraphStyleRange`, specifying text alignment, text direction, line height, and text indent styling

[`TextStyle`](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/TextStyle.md.txt) is for use
in the `Text` composable, whereas [`SpanStyle`](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/SpanStyle.md.txt)
and [`ParagraphStyle`](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/ParagraphStyle.md.txt)
is for use in `AnnotatedString`. For more information about multiple styles in
a paragraph, see [Add multiple styles in a paragraph](https://developer.android.com/develop/ui/compose/text/style-paragraph.md.txt#multiple-paragraph-styles).

`AnnotatedString` has a [type-safe
builder](https://kotlinlang.org/docs/reference/type-safe-builders.html)
to make it easier to create: [`buildAnnotatedString`](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/package-summary.md.txt#buildAnnotatedString(kotlin.Function1)).


```kotlin
@Composable
fun MultipleStylesInText() {
    Text(
        buildAnnotatedString {
            withStyle(style = SpanStyle(color = Color.Blue)) {
                append("H")
            }
            append("ello ")

            withStyle(style = SpanStyle(fontWeight = FontWeight.Bold, color = Color.Red)) {
                append("W")
            }
            append("orld")
        }
    )
}
```

<br />

![The words](https://developer.android.com/static/develop/ui/compose/images/text-inline-styles.png)

### Display HTML with links in text

Use [`AnnotatedString.fromHtml()`](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/AnnotatedString.Companion.md.txt#(androidx.compose.ui.text.AnnotatedString.Companion).fromHtml(kotlin.String,androidx.compose.ui.text.TextLinkStyles,androidx.compose.ui.text.LinkInteractionListener)) to display HTML-formatted text with
clickable links in your Jetpack Compose application. This function converts a
string with HTML tags into an `AnnotatedString`, allowing for styling and link
handling.

#### Example: HTML with styled link

This snippet renders HTML-formatted text with a link, applying specific styling
to the link:


```kotlin
@Composable
fun AnnotatedHtmlStringWithLink(
    modifier: Modifier = Modifier,
    htmlText: String = """
       <h1>Jetpack Compose</h1>
       <p>
           Build <b>better apps</b> faster with <a href="https://www.android.com">Jetpack Compose</a>
       </p>
    """.trimIndent()
) {
    Text(
        AnnotatedString.fromHtml(
            htmlText,
            linkStyles = TextLinkStyles(
                style = SpanStyle(
                    textDecoration = TextDecoration.Underline,
                    fontStyle = FontStyle.Italic,
                    color = Color.Blue
                )
            )
        ),
        modifier
    )
}
```

<br />

##### Key points about the code

- `AnnotatedString.fromHtml()` converts the `htmlText` string into an
  [`AnnotatedString`](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/AnnotatedString.md.txt). The `linkStyles` parameter customizes link appearance.

- `TextLinkStyles` defines the style for links within the HTML. `SpanStyle` sets
  text decoration, font style, and color for the links.

- The [`Text`](https://developer.android.com/reference/kotlin/androidx/compose/material/Text.composable.md.txt#Text(androidx.compose.ui.text.AnnotatedString,androidx.compose.ui.Modifier,androidx.compose.ui.graphics.Color,androidx.compose.ui.unit.TextUnit,androidx.compose.ui.text.font.FontStyle,androidx.compose.ui.text.font.FontWeight,androidx.compose.ui.text.font.FontFamily,androidx.compose.ui.unit.TextUnit,androidx.compose.ui.text.style.TextDecoration,androidx.compose.ui.text.style.TextAlign,androidx.compose.ui.unit.TextUnit,androidx.compose.ui.text.style.TextOverflow,kotlin.Boolean,kotlin.Int,kotlin.Int,kotlin.collections.Map,kotlin.Function1,androidx.compose.ui.text.TextStyle)) composable displays the resulting `AnnotatedString`.

##### Result

This snippet enables "Jetpack Compose" as a clickable link, styled with blue color,
underlined, and italicized:
![An H1 heading 'Jetpack Compose' followed by 'Build better apps with Jetpack
Compose', where Jetpack Compose is a clickable link styled with blue color,
underline, and italics.](https://developer.android.com/static/develop/ui/compose/images/text/AnnotatedHtmlStringWithLink.png) **Figure 2.** A heading and paragraph, where 'Jetpack Compose' in the paragraph is a clickable, styled link.

## Enable advanced styling with `Brush`

To enable more advanced text styling, you can use the [`Brush`](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Brush.md.txt) API with
[`TextStyle`](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/TextStyle.md.txt) and [`SpanStyle`](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/SpanStyle.md.txt). In any place where you would typically
use `TextStyle` or `SpanStyle`, you can now also use `Brush`.

### Use a brush for text styling

Configure your text using a built-in brush within `TextStyle`. For example, you
can configure a [`linearGradient`](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Brush.md.txt#linearGradient(kotlin.Array,androidx.compose.ui.geometry.Offset,androidx.compose.ui.geometry.Offset,androidx.compose.ui.graphics.TileMode)) brush to your text as follows:

```kotlin
val gradientColors = listOf(Cyan, LightBlue, Purple /*...*/)

Text(
    text = text,
    style = TextStyle(
        brush = Brush.linearGradient(
            colors = gradientColors
        )
    )
)
```
![Text that reads, 'Do not allow people to dim your shine because they are blinded. Tell them to put some sunglasses on.', colored with a linear gradient from cyan through blue to purple.](https://developer.android.com/static/develop/ui/compose/images/components/previews/android_compose_text_brush.png) **Figure 3.** Using Brush API's `linearGradient` function with a defined list of colors.

You are not limited to this particular color scheme or style of coloring. While
we have provided a simple example to highlight, use any of the built-in
[brushes](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/Brush.md.txt) or even just a [`SolidColor`](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/SolidColor.md.txt) to enhance your text.

### Integrations

Since you can use `Brush` alongside both `TextStyle` and `SpanStyle`,
integration with [`TextField`](https://developer.android.com/reference/kotlin/androidx/compose/material/TextField.composable.md.txt#TextField(androidx.compose.ui.text.input.TextFieldValue,kotlin.Function1,androidx.compose.ui.Modifier,kotlin.Boolean,kotlin.Boolean,androidx.compose.ui.text.TextStyle,kotlin.Function0,kotlin.Function0,kotlin.Function0,kotlin.Function0,kotlin.Boolean,androidx.compose.ui.text.input.VisualTransformation,androidx.compose.foundation.text.KeyboardOptions,androidx.compose.foundation.text.KeyboardActions,kotlin.Boolean,kotlin.Int,kotlin.Int,androidx.compose.foundation.interaction.MutableInteractionSource,androidx.compose.ui.graphics.Shape,androidx.compose.material.TextFieldColors)) and [`buildAnnotatedString`](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/package-summary.md.txt#buildAnnotatedString(kotlin.Function1)) is seamless.

For more information about using the brush API within a `TextField`, see
[Style input with Brush API](https://developer.android.com/develop/ui/compose/text/user-input.md.txt#style-input).

#### Additional styling using `SpanStyle`

##### Apply a brush to a span of text

If you only want to apply a brush to parts of your text, use
[`buildAnnotatedString`](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/package-summary.md.txt#buildAnnotatedString(kotlin.Function1)) and the [`SpanStyle`](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/SpanStyle.md.txt) API, along with your brush
and gradient of choice.

```kotlin
Text(
    text = buildAnnotatedString {
        append("Do not allow people to dim your shine\n")
        withStyle(
            SpanStyle(
                brush = Brush.linearGradient(
                    colors = rainbowColors
                )
            )
        ) {
            append("because they are blinded.")
        }
        append("\nTell them to put some sunglasses on.")
    }
)
```
![Three lines of text where only the middle line, 'because they are blinded.', is colored with a rainbow linear gradient.](https://developer.android.com/static/develop/ui/compose/images/components/previews/android_compose_text_annotatedstring_brush.png) **Figure 4.** Using a default brush with `linearGradient` as a style for `Text`.

##### Opacity in a span of text

To adjust the opacity of a particular span of text, use [`SpanStyle`](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/SpanStyle.md.txt)'s
optional `alpha` parameter. Use the same brush for
both parts of a text, and change the alpha parameter in the corresponding span.
In the code sample, the first span of text displays at half opacity
(`alpha =.5f`) while the second displays at full opacity (`alpha = 1f`).

```kotlin
val brush = Brush.linearGradient(colors = rainbowColors)

buildAnnotatedString {
    withStyle(
        SpanStyle(
            brush = brush, alpha = .5f
        )
    ) {
        append("Text in ")
    }
    withStyle(
        SpanStyle(
            brush = brush, alpha = 1f
        )
    ) {
        append("Compose ❤️")
    }
}
```
![The text 'Text in Compose' and a heart emoji, colored with a rainbow gradient, where 'Text in' is drawn at half opacity.](https://developer.android.com/static/develop/ui/compose/images/components/previews/android_compose_text_alpha_brush.png) **Figure 5.** Using `buildAnnotatedString` and `SpanStyle`'s alpha parameter, along with `linearGradient` to add opacity to a span of text.

## Apply marquee effect to text

You can apply the [`basicMarquee`](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.md.txt#(androidx.compose.ui.Modifier).basicMarquee(kotlin.Int,androidx.compose.foundation.MarqueeAnimationMode,kotlin.Int,kotlin.Int,androidx.compose.foundation.MarqueeSpacing,androidx.compose.ui.unit.Dp)) modifier to any composable to
produce an animated scrolling effect. The marquee effect occurs if the content
is too wide to fit in the available constraints. By default, `basicMarquee` has
certain configurations (such as velocity and initial delay) set, but you can
modify these parameters to customize the effect.

The following snippet implements a basic marquee effect on a `Text` composable:

```kotlin
@Composable
fun BasicMarqueeSample() {
    // Marquee only animates when the content doesn't fit in the max width.
    Column(Modifier.width(400.dp)) {
        Text(
            "Learn about why it's great to use Jetpack Compose",
            modifier = Modifier.basicMarquee(),
            fontSize = 50.sp
        )
    }
}
```
![Large text inside an outlined 400 dp wide box, scrolling horizontally with the basicMarquee modifier because it's too wide to fit.](https://developer.android.com/static/develop/ui/compose/images/text/previews/android_compose_text_marquee.png) **Figure 6.** The `basicMarquee` modifier applied to text.

## Additional resources

- [Brushing Up on Compose Text Coloring](https://medium.com/androiddevelopers/brushing-up-on-compose-text-coloring-84d7d70dd8fa)
- [Animating brush Text coloring in Compose](https://medium.com/androiddevelopers/animating-brush-text-coloring-in-compose-%EF%B8%8F-26ae99d9b402)
- [Support multiple links in a single string of text](https://developer.android.com/develop/ui/compose/quick-guides/content/support-multiple-links.md.txt)

## Recommended for you

- Note: link text is displayed when JavaScript is off
- [Style paragraph](https://developer.android.com/develop/ui/compose/text/style-paragraph.md.txt)
- [Material Design 2 in Compose](https://developer.android.com/develop/ui/compose/designsystems/material.md.txt)
- [Graphics Modifiers](https://developer.android.com/develop/ui/compose/graphics/draw/modifiers.md.txt)