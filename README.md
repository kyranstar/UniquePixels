# UniquePixels

**Repaints any image so that every pixel is a different color — no shade is ever used twice — while keeping the picture recognizable.**

![Input (left) and the same image rebuilt so that no two pixels share a color (right)](docs/example.png)

UniquePixels is a Java/Swing desktop app that reconstructs a source image from a palette of distinct colors, giving each pixel a color that appears exactly once. It samples a large candidate palette across the RGB cube, stores it in a 3-D [k-d tree](https://en.wikipedia.org/wiki/K-d_tree), and for every pixel pulls the nearest still-unused color — then deletes that color so it can never appear again.

## Features

- **Every pixel unique.** Candidate colors are sampled across the RGB cube and each is used at most once — placing a color removes it from the palette.
- **Fast nearest-color search** via a 3-D k-d tree over RGB space, periodically pruned and rebalanced as colors are consumed.
- **Six fill orders** — left, right, up, down, and inward / outward spirals — that change how the reconstruction grows.
- **Four color-target modes** — exact single pixel, 3×3 source average, 5×5 output average, and random 5×5 sampling.
- **Adjustable accuracy** (0.25×–5×), trading palette size (match quality) against speed.
- **Live side-by-side preview** with a running completion percentage; the finished picture is written to `image.png`.

## Run it

Requires a JDK (the project targets Java 8, and also builds and runs on current JDKs) and a desktop environment for the Swing UI.

```bash
cd Painting
javac -d bin $(find src -name '*.java')
java -cp bin main.Program
```

Then **Pick image** to load a source (max area ~255³ pixels), choose a direction, comparison mode, and accuracy, and click **Run**. The result is written to `image.png` in the working directory. (`Painting/` is also an Eclipse project you can import directly.)

## How it works

The candidate palette is a uniform grid sampled through the RGB cube — sized to cover every pixel, scaled by the accuracy setting — and inserted into a 3-D k-d tree. Pixels are visited in the chosen order; for each one the app computes a target color (the source pixel, or a neighborhood average), asks the tree for the nearest color still available, paints it, and deletes it so it cannot recur. Every ~2,500 placements the tree is pruned and rebalanced so lookups stay fast as the palette shrinks.

An example on a real photograph (from the original author):

<img width="360" src="https://i.imgur.com/PerxjeK.jpg"> <img width="360" src="https://i.imgur.com/gd7MCD9.png">

---

Tech: Java (Swing/AWT). The bundled `kdtree` package is adapted from the [Java Machine Learning Library](http://java-ml.sourceforge.net/) (Simon Levy / Thomas Abeel), GPLv2.
