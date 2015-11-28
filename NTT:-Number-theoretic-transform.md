What one need to know in order to implement N*logN Reed-Solomon error-correction codes

# NTT implementation

Prerequsites:
* [Complex arithmetic](https://en.wikipedia.org/wiki/Complex_number), in particular add/sub/mul, powers, roots and polar form
* [Finite fields](https://en.wikipedia.org/wiki/Finite_field), with the same topics in mind

Topics:
* [Discrete Fourier transform](https://en.wikipedia.org/wiki/Discrete_Fourier_transform)
* [Fast Fourier transform](https://en.wikipedia.org/wiki/Fast_Fourier_transform) and in particular [Cooley–Tukey FFT algorithm](https://en.wikipedia.org/wiki/Cooley%E2%80%93Tukey_FFT_algorithm) as N*logN algorithm implementing DFT
* [Number-theoretic transform](https://en.wikipedia.org/wiki/Discrete_Fourier_transform_(general)) as modified FFT employing the same add/sub/mul operations and roots of 1, but in Galois field

Once you grasped all these topics, you can grab some FFT implementation and convert it to NTT.

# NTT meaning

If source vector `A = (A0, A1...A[n-1])` represents polynomial `A(x) = A0 + A1*x + ... + A[n-1]*x**(n-1)`, then NTT(A,a) computes polynomial values at the points `1, a, a**2 ... a**(n-1)`, representing `n` roots of power `n` of 1 (if `a` is a primitive root of power `n` of 1). It's equivalent to multiplying vector `A` to [Vandermonde Matrix](https://en.wikipedia.org/wiki/Vandermonde_matrix) defined by these points. So, NTT converts polynom coefficients to polynom values at these specific points, and iNTT (inverse NTT) reverses this transformation. iNTT is almost the same as NTT, i.e. `iNTT(A,a) = NTT(A,-a)/n` (with an element-wise division) reverses the effect of `NTT(A,a)`.

This means that `NTT(A,a)` provides us the fast way to convert polynom coefficients `A` to values at `a**i` points and vice versa.

# RS meaning

The idea behind Reed-Solomon `n+k` encoding (i.e. with `n` source words and `k` ecc words) is simple: multiply source vector `A` to some fixed matrix `M[n*k]` and get resulting vector `C`. Decoding needs a mutiplication of combined vector (A,C) to inverse of combined matrix `(I,M)` where `I[n*n]` is identity matrix. Of course, the decoding required only when we lost some values in `A`, so real decoding combines alive values in `A` and `C` to vector of size `n` (if more values are alive, they are just ignored), then deletes from `(I,M)` combined matrix the `k` lines corresponding to deleted values and then mutiplies partial `(A,C)` vector of size `n` to inverse of partial `(I,M)` matrix of size `n*n`. This operation computes the original `A` vector. And of course, all computations are performed in some Galois Field to ensure that all the intermediate results still fit to some 8-32 bit word.

Therefore, all that we need are guarantees that any `n` lines of the `(I,M)` combined matrix form a invertible matrix. If that's true, then we have an [MDS code](https://en.wikipedia.org/wiki/Erasure_code#Optimal_erasure_codes) - we can lose any `k` words and restore the original data from `n` remaining ones.