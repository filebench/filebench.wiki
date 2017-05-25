## Description

In its earlier versions, Filebench supported the concept of **random variables**. A fixed set of random variable distributions - uniform, gamma, and table - were supported. To add a new distribution a user would have to modify the WML and write new code inside Filebench.

Filebench **custom variables** are designed to allow easier addition of new distributions to Filebench. Every distribution is implemented in a separate library. A user can easily implement a new distribution by implementing a well defined interface, without the need to change WML or understand Filebench's code.

Random variables currently supported by Filebench should eventually be replaced by cvars. Later we'll add "DEPRICATED" warning to the regular/random Filebench variables. Even later we'll remove their support completely.

## Listing supported custom variables

To list available cvar types:

```
$ filebench -c
0.000: Allocated 173MB of shared memory
Custom variable types supported:
  cvar-gamma
  cvar-erlang
  cvar-weibull
  cvar-lognormal
  cvar-exponential
  cvar-normal
  cvar-triangular
  cvar-uniform
```

To list the parameters and the version of the corresponding cvar type:

```
$ filebench -c cvar-gamma
0.000: Allocated 173MB of shared memory
Custom variable type: cvar-gamma
Supporting library: /usr/local/lib/filebench/libcvar-gamma.so
Version: 0.1.1 (alpha)
Usage:
	parameter	default
	---------	-------
	mean		4096.0
	gamma		1.5
Use ';' to delimit parameters and ':' to delimit key-value pairs.
Example: 'mean:4096.0;gamma:1.5'
```

## WML Syntax

The following directive defines a new custom variable in WML:

```
define cvar name=$<mycvar>,type=<mytype>,parameters=<parameter string>,min=<minimum value>,max=<maximum value>,round=<round off value>
```

After '$mycvar' is defined it can be used anywhere in the workload description where a constant number can be used.


## Creating your own distribution

Read this page on how to create your own distirbutions: 

## Supported Distributions

#### Uniform Distribution

DOMAIN: [a;b]

<math> f(x; a, b) = {1 \over {b - a}} </math>

<math> F(x; a, b) = {x - a \over {b - a}} </math>

<math> E(a,b) = {(b - a) \over 2} </math>

[[images/Uniform-PDF.png]]
[[images/Uniform-CDF.png]]

#### Exponential Distribution

DOMAIN: <math> [0:+\infty) </math>

<math> f(x; \lambda) = \lambda e^{-\lambda x} </math>

<math> F(x; \lambda) = 1 - e^{-\lambda x} </math>

<math> E(\lambda) = {1 \over \lambda}  </math>

[[images/Exponential-PDF.png]]
[[images/Exponential-CDF.png]]

#### Erlang and Gamma Distributions

DOMAIN: <math> [0:+\infty) </math>

<math> f(x; k, \lambda) = {\lambda^{k} x^{k-1} e^{-\lambda x} \over \Gamma(k)} </math>

<math> F(x; k, \lambda) = {\gamma(k, \lambda x) \over \Gamma(k)} </math>

<math> E(k,\lambda) = {k \over \lambda} </math>

In Erlang distribution <math>k</math> is an integer. In Gamma distribution <math>k</math> is a real number.

NOTICE: <math>\gamma()</math> above is a '''non-normalized''' incomplete gamma function. Gnuplot's <math>igamma()</math> function, however, is already '''normalized''' (i.e., divided by <math>\Gamma(k)</math>).

[[images/Erlang-Gamma-PDF.png]]
[[images/Erlang-Gamma-CDF.png]]

#### Weibull Distribution

DOMAIN: <math> [0:+\infty] </math>

<math> f(x; k, \lambda) = {k \over \lambda} \left({x \over \lambda}\right)^{k - 1} e^{\left({- {x \over \lambda}}\right) ^ k} </math>

<math> f(x; k, \lambda) = 1 - e^{\left(-{x \over \lambda}\right)^k}</math>

<math> E(k, \lambda) = \lambda \Gamma(1 + {1 \over k})</math>

[[images/Weibull-PDF.png]]
[[images/Weibull-CDF.png]]

#### Normal Distribution

DOMAIN: <math> [-\infty:+\infty] </math>

<math> f(x; \mu, \sigma) = {1 \over \sigma \sqrt{2\pi}} e^{- {(x - \mu)^2 \over 2\sigma^2}} </math>

<math> f(x; \mu, \sigma) = {1 \over 2} \left[ 1 + erf\left({ x - \mu \over \sqrt{2 \sigma^2}}\right) \right] </math>

<math> E(\mu, \sigma) = \mu </math>

[[images/Normal-PDF.png]]
[[images/Normal-CDF.png]]

#### Log-normal Distribution

DOMAIN: <math> [0; +\infty) </math>

<math> f(x;\mu,\sigma) = {1 \over x \sqrt{2\pi\sigma}} e^{(ln x - \mu)^2 \over 2 \sigma^2}  </math>

<math> F(x;\mu,\sigma) = {1 \over 2} + {1 \over 2} erf \left[ {ln x - \mu \over \sigma \sqrt{2}}  \right]</math>

<math> E(\mu, \sigma) = e^{\mu + {\sigma^2 \over 2}} </math>

[[images/Log-normal-PDF.png]]
[[images/Log-normal-CDF.png]]
