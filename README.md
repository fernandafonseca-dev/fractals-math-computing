# 🌀 Mandelbrot and Julia Fractals

Web application that generates images of the Mandelbrot and Julia sets from parameters chosen by the user. Built for the Mathematics for Computing course at FATEC Jacareí.

<img src="https://skillicons.dev/icons?i=python,flask,html,css" height="40" alt="python, flask, html, css">

## ✨ Features

- Choose between the Mandelbrot and Julia sets
- Adjust the complex number, step and maximum iterations
- Color scale based on how fast each point diverges
- Checks the parameters and explains what needs fixing

## 🛠️ Technologies

- **Back-end:** Python, Flask
- **Image generation:** Pillow
- **Front-end:** HTML5, CSS3

## 🚀 How to run

You need [Python](https://www.python.org/) 3.10 or later.

```bash
git clone https://github.com/fernandafonseca-dev/fractals-math-computing.git
cd fractals-math-computing
python -m venv .venv
```

Activate the virtual environment:

```bash
# Windows
.venv\Scripts\activate

# Linux or macOS
source .venv/bin/activate
```

Install the dependencies and start the application:

```bash
pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:5000`.

## 🎛️ Parameters

| Parameter | Range | What it does |
|:--|:--|:--|
| Set | Mandelbrot or Julia | Chooses the fractal |
| Real and imaginary parts | Any number | Sets the constant `c` in Julia, or shifts the view in Mandelbrot |
| Step | 0.002 to 0.05 | Smaller steps give more detail and take longer |
| Iterations | 20 to 500 | Maximum repetitions to check if a point diverges |

Good starting points: Mandelbrot with `-0.5` and `0`, or Julia with `-0.12` and `0.74`.

## 🧮 How it works

For each point, the application repeats `z(n+1) = z(n)² + c`. When the absolute value of `z` goes above 2, the point diverges and gets a color based on the iteration. Points that do not diverge within the limit stay black.

- **Mandelbrot:** `z` starts at 0 and each point defines `c`
- **Julia:** `c` is fixed and each point defines the initial `z`

The project is a Python adaptation of the mathematical idea presented in class.

## 👩‍💻 Author

**Fernanda Fonseca** · [GitHub](https://github.com/fernandafonseca-dev) · [LinkedIn](https://www.linkedin.com/in/fernanda-fonseca-37b9893b6/) · [Portfolio](https://fatec-jacarei-dsm-portfolio.github.io/ra2581392613004/)
