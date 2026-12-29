# DataInterpolationAnalyzer

Reads x–y data from a text file, interpolates it linearly and computes its numerical derivative.

![Interpolation](interpolation_plot.png)

![Derivative](derivative_plot.png)

## Method

- Linear interpolation with `numpy.interp`
- Second-order central differences on the data points with `numpy.gradient`

## Input data

The included `data-der.txt` is a generated sample: 25 points of y = sin(x) on [0, 2π]. The exact derivative cos(x) is therefore known, and the largest error of the numerical derivative is 0.022.

To use your own data, provide a text file with two whitespace-separated columns (x and y, with x increasing) and call `plot_interpolation_and_derivative("your_file.txt")`.

## How to run

```bash
git clone https://github.com/Ronanasr/DataInterpolationAnalyzer.git
cd DataInterpolationAnalyzer
pip install numpy matplotlib jupyterlab
jupyter lab DataInterpolationAnalyzer.ipynb
```

## License

MIT License, see [LICENSE](LICENSE).
