## `random` Primitive
Create a new random data element of the requested dimensions that is filled using random numbers distributed based on the given arguments

### Syntax
`random(<operand>)`

`random(<operand>, <operand>)`

### Arguments
* dimensions: Specifies the number of dimensions of the newly created data element
            This value can either be another data element, in which case the newly created element will have the same dimensions. This can also be a list of values to use as the dimensions for the newly created data element.
* parameters: (optional) Specifies what distribution to use to generate the random numbers. This has to be a list of parameters where the first list element is the name of the distribution to use (see below). The remaining list elements are specific to the distribution selected.  (default: <code>make_list("normal", 0.0, 1.0)</code>).

> Note: Possible values for \a parameters
>
`make_list("uniform", min, max)`
* Produces integer values evenly distributed across a range ([min, max): range
of generated values)

`make_list("bernoulli", p)`
* Produces random boolean values, according to the discrete probability
function (p: probability of a trial generating true)

`make_list("binomial", t, p)`
* Produces random non-negative integer values, distributed according to the
discrete binomial probability function (t: number of trials, p: probability of
a trial generating true)

`make_list("negative_binomial", k, p)`
* Produces random non-negative integer values, distributed according to the
discrete negative binomial probability (k: number of trial failures, p:
 probability of a trial generating true)

`make_list("geometric", p)`
* Produces random non-negative integer values, distributed according to
the discrete geometric probability function (p: probability of a trial
 generating true)

`make_list("poisson", mean)`
* Produces random non-negative integer values, distributed according to
discrete Poisson probability function (mean: the mean of the
distribution)

`make_list("exponential", lambda)`
* Produces random non-negative floating-point values, distributed
according to the exponential probability density function (lambda: the
rate parameter)

`make_list("gamma", alpha, beta)`
* Produces random positive floating-point values, distributed according
to the gamma probability density function (alpha: shape, beta: scale)

`make_list("weibull", a, b)`
* Produces random positive floating-point values, distributed according
to the Weibull probability density function (a: shape, b: scale)

`make_list("extreme_value", a, b)`
* Produces random positive floating-point values, distributed according
to the extreme value probability density function, also known as Gumbel
Type I, log-Weibull, or Fisher-Tippett Type I distribution (a:
location, b: scale)

`make_list("normal", mean, stddev)`
* Generates random numbers according to the Normal (or Gaussian) random
number distribution (mean: mean, stddev: standard deviation)

`make_list("lognormal", m, s)`
* Produces random numbers according to a log-normal distribution (m:
log-scale, s: shape)

`make_list("chi_squared", n)`
* Produces random positive floating-point values, distributed according
to the Chi-squared probability density function (n: degrees of freedom)

`make_list("cauchy", a, b)`
* Produces random positive floating-point values, distributed according
to the Cauchy (Lorentz) probability density function (a: location, s:
scale)

`make_list("fisher_f", m, n)`
* Produces random positive floating-point values, distributed according
to the f-probability density function (m: degrees of freedom, n:
degrees of freedom)

`make_list("student_t", n)`
* Produces random positive floating-point values, distributed according
to the student probability density function (n: degrees of freedom)

### Example(s)
#### Case: 
```scheme
cout(random(1))
cout(random(2))
cout(random(make_list(2, 2)))
cout(random(make_list(2, 2), make_list("poisson", 5)))
```
```
-1.22215
[-1.84159, -0.568245]
[[-0.578089, 1.10741], [-0.250675, -0.765448]]
[[6, 6], [2, 3]]
```