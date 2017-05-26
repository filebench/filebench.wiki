## Description

Before version 1.5, Filebench implemented the concept of **random variables**. Only three random variable distributions were supported: `uniform`, `gamma`, and `table`. To add a new distribution to Filebench a user would have to modify both WML grammar and Filebench internals.

Filebench **custom variables** (supported starting from version 1.5) were designed to simplify the addition of new distributions to Filebench. Every custom variable distribution is implemented in a separate dynamically loaded library. To add a new distribution, user simply needs to implement a well defined interface consisting of 2 to 8 functions.

Custom variables will completely replace random variables in the near future. We will first add `DEPRICATED` warning to the regular/random Filebench variables. Later, we will remove random variables support completely.

## Listing supported custom variable types

To list support custom variable types:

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

To list the version and parameters (with their default values) of a specific custom variable type:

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

## Custom variables WML syntax

To use a custom variable one first needs to define it. The following directive defines a new custom variable in WML:

```
set $<varname>=cvar(type=<type>,parameters=<parameters>[,min=<min>][,max=<max>][,round=<round>])
```

For example, the snippet below define a `$filesize` custom variable that follows gamma distribution with mean equal to 128KiB, gamma equal to 1.5, minimum and maximum values of 4KiB and 512KiB (respectively), and every value of `$filesize` being a multiple of 4KiB. Furthemore, the snippet below also asks Filebench to create file with $filesize distribution:

```
set $filesize=cvar(type=cvar-gamma,parameters=mean:131072;gamma:1.5,min=4096,max=524288,round=4096)

define fileset name=myfileset,path=/tmp/,entries=1000,filesize=$filesize,prealloc                              

create files
```

The following attributes can to be defined:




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
