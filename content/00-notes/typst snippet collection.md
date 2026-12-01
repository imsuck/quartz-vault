---
tags:
  - atomic
up:
created: 2026-11-25
status: open
publish: true
---

Convert content to string

https://github.com/typst/typst/discussions/3876#discussioncomment-9016808

```
#let to-string(content) = {
  if content.has("text") {
    if type(content.text) == "string" {
      content.text
    } else {
      to-string(content.text)
    }
  } else if content.has("children") {
    content.children.map(to-string).join("")
  } else if content.has("body") {
    to-string(content.body)
  } else if content == [ ] {
    " "
  }
}
```

---

Flexible caption

https://forum.typst.app/t/using-flex-caption-from-a-template-yields-long-captions-instead-of-short/7054/8

```
#let in-outline = state("in-outline", false)

#show outline: it => in-outline.update(true) + it + in-outline.update(false)

#let flex-caption(short, long) = context {
  if in-outline.get() { [#short] } else {
    if (long == []) [#strong(short)] else [#strong(short). #long]
  }
}
```

---

Manually select which equation to be numbered

https://forum.typst.app/t/how-to-conditionally-enable-equation-numbering-for-labeled-equations/977/2

```
#let eq(eq, id: none) = context {
  set math.equation(
    numbering: if id == none { none } else { numbering("(1)") },
  )

  if id == none {
    eq
  } else {
    [#eq #label(id)]
  }
}

#let eqref(label) = link(label)[(#ref(label, supplement: none))]
```

---

Nested alignment (broken on obsidian and website

https://github.com/typst/typst/issues/7969#issuecomment-4130257502

```
#let vbu(it) = $bold(upright(it))$
$
  & (delta S [Phi_(n,S)^h (Phi_(S,S)^h,pi),"traces"(Phi_(S,S)^h,pi),Phi_(S,S)^h,pi])/(delta Phi_(S,S)^h (eta', vbu(k))) \
  = & integral dif eta' integral_(vbu(k)') #block($ (&sum_(n=0)^(S-1) cancel((delta S[Phi_(n,S)^h, "traces", Phi_(S,S)^h, pi])/(delta Phi_(n,S)^h (eta', vbu(k)'))) (delta Phi_(n,S)^h (Phi_(S,S)^h,pi) (eta', vbu(k)'))/(delta Phi_(S,S)^h (eta, vbu(k))) \
    + & cancel((delta S[Phi_(n,S)^h, "traces", Phi_(S,S)^h, pi])/(delta ("traces") (eta', vbu(k)'))) (delta"traces"(Phi_(S,S)^h,pi) (eta', vbu(k)'))/(delta Phi_(S,S)^h (eta, vbu(k)))) + (delta S[Phi_(n,S)^h, "traces", Phi_(S,S)^h, pi])/(delta Phi_(S,S)^h (eta, vbu(k))) $)
$
```

$$
#let vbu(it) = $bold(upright(it))$

  & (delta S [Phi_(n,S)^h (Phi_(S,S)^h,pi),"traces"(Phi_(S,S)^h,pi),Phi_(S,S)^h,pi])/(delta Phi_(S,S)^h (eta', vbu(k))) \
  = & integral dif eta' integral_(vbu(k)') #align(bottom, block($ (&sum_(n=0)^(S-1) cancel((delta S[Phi_(n,S)^h, "traces", Phi_(S,S)^h, pi])/(delta Phi_(n,S)^h (eta', vbu(k)'))) (delta Phi_(n,S)^h (Phi_(S,S)^h,pi) (eta', vbu(k)'))/(delta Phi_(S,S)^h (eta, vbu(k))) \
    + & cancel((delta S[Phi_(n,S)^h, "traces", Phi_(S,S)^h, pi])/(delta ("traces") (eta', vbu(k)'))) (delta"traces"(Phi_(S,S)^h,pi) (eta', vbu(k)'))/(delta Phi_(S,S)^h (eta, vbu(k)))) + (delta S[Phi_(n,S)^h, "traces", Phi_(S,S)^h, pi])/(delta Phi_(S,S)^h (eta, vbu(k))) $))
$$

Source: an excerpt from [arXiv:2509.08888](https://arxiv.org/abs/2509.08888).

---

LaTeX's `\cancelto` equivalent

```
#let cancelto(body, to, scale: 1.0, pad-x: 0.5em, pad-top: 0.75em) = context {
  let _body = math.equation(block: true, body)
  let dims = measure(_body)
  let w = dims.width.pt() + pad-x.to-absolute().pt()
  let h = dims.height.pt() + pad-top.to-absolute().pt()

  let diag = calc.sqrt(w * w + h * h) * 1pt
  let angle = calc.atan2(w, -h)
  let arrow-len = diag * scale
  let half-len = arrow-len / 2

  // Arrowhead tip offset from center + horizon
  let tip-dx = (half-len + 4pt) * calc.cos(angle)
  let tip-dy = (half-len + 4pt) * calc.sin(angle)

  box(
    inset: (right: pad-x, top: pad-top),
    {
      $math.display(body)$
      place(
        center + horizon,
        rotate(angle, math.stretch(sym.arrow.r, size: arrow-len)),
      )
      place(
        center + horizon,
        dx: tip-dx,
        dy: tip-dy,
        text(0.75em, to),
      )
    },
  )
}
```

## References
