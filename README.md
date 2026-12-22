# Triangle Pixelate

> **Archived.** This project continues as [mosaic-art](https://github.com/Mordelia/mosaic-art),
> which merges it with [voronoi-art](https://github.com/Mordelia/voronoi-art). The same triangles,
> plus hexagons, squares and Voronoi cells, SVG output, and 350 to 1300 times faster on the sample
> photo. Equivalent command: `mosaic-art triangles input.jpg output.png -s 20`.
> The code below stays as it was; its history is also kept in mosaic-art under `legacy/trixel-art/`.

This Python tool transforms any image into a mosaic of equilateral triangles, creating a unique geometric effect. Each triangle is colored either by the average color or by the most frequent color in its area.

## Features
- Converts images into a tessellation of equilateral triangles (hexagonal grid)
- Adjustable triangle size
- Option to use the dominant color (most frequent) or the average color for each triangle
- Option to use a grayscale
- Option to use many CPU cores

## Example
Below is an example using the file `japan.jpg` with a triangle size of 100:

**Original image:**

![japan.jpg](japan.jpg)

**Transformed image:**

![japan-transformated.png](japan-transformated.png)

**Grayscale image:**

![japan-transformated-gray.png](japan-transformated-gray.png)

## Usage

Install dependencies:

```bash
pip install numpy pillow
```

Run the script:

```bash
python triangle_pixelate.py input_image output_image [triangle_size] [--dominant] [--grayscale] [--workers=N]
```

- `input_image`: Path to the input image
- `output_image`: Path to the output image
- `triangle_size`: Size of the triangles (default: 20)
- `--dominant`: Use the most frequent color instead of the mean
- `--grayscale`: Output in grayscale (triangles filled with gray values)
- `--workers=N`: Number of worker processes to use (e.g. `--workers=4`)

Example:

```bash
python triangle_pixelate.py japan.jpg japan-transformated.png 100 --workers=4
```

## License
MIT
