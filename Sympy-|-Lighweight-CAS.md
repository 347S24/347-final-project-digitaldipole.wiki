[Link](https://docs.sympy.org/latest/index.html)

## Install
`python -m pip install sympy`
* Make sure `mpmath` was included by running: `pip list | grep mpmath`

## General Features
See [this](https://docs.sympy.org/latest/tutorials/intro-tutorial/features.html)

## Rendering
### LaTeX:

```
>>> print(latex(Integral(sqrt(1/x), x)))
\int \sqrt{\frac{1}{x}}\, dx
```

Of course this will require a way to render the output

### MathML:

```
>>> from sympy.printing.mathml import print_mathml
>>> print_mathml(Integral(sqrt(1/x), x))

<apply>
    <int/>
    <bvar>
        <ci>x</ci>
    </bvar>
    <apply>
        <root/>
        <apply>
            <power/>
            <ci>x</ci>
            <cn>-1</cn>
        </apply>
    </apply>
</apply>
```
