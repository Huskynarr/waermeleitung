# Contributing to Math-IT Projects

Thank you for your interest in contributing to scientific visualizations at Albert-Ludwigs-Universität Freiburg!

## Guidelines

1. **Modular Design**: Keep code self-contained within the project directory.
2. **Code Style**: Use semantic markup for HTML, clean styling in CSS, and comments in JavaScript/Python.
3. **Kiosk Optimization**: Ensure all interface elements are large enough for touchscreen interactions.
4. **Mathematical Depth**: Any game addition or feature must be accompanied by an update in the Mathematics tab explaining the scientific context.
5. **Self-contained**: `index.html` must not load anything from the network (no fonts, CDNs, images).
   The CI job checks this.
6. **Bilingual**: every user-facing text needs a German and an English entry in `TEXTE`.
7. **Accessibility**: respect `prefers-reduced-motion`, keep keyboard operation and visible focus.
8. **Screenshot**: after visible changes, update `screenshot.png` (960×600, `index.html?demo=1&lang=de`), e.g.
   `google-chrome --headless=new --window-size=960,600 --screenshot=screenshot.png "file://$PWD/index.html?demo=1&lang=de"`.
9. Update `CHANGELOG.md` with every merge request.
10. **Where to push**: open merge requests on elrond (gitlab.mathematik.privat). gitlab.uni-freiburg.de and
    GitHub are push mirrors; commits made there are overwritten.
