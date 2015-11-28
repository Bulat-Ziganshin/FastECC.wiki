# NTT implementation

Prerequsites:
* [Complex arithmetic](https://en.wikipedia.org/wiki/Complex_number), in particular add/sub/mul, powers, roots and polar form
* [Finite fields](https://en.wikipedia.org/wiki/Finite_field), with the same topics in mind

* [Discrete Fourier transform](https://en.wikipedia.org/wiki/Discrete_Fourier_transform)
* [Fast Fourier transform](https://en.wikipedia.org/wiki/Fast_Fourier_transform) and in particular [Cooley–Tukey FFT algorithm](https://en.wikipedia.org/wiki/Cooley%E2%80%93Tukey_FFT_algorithm) as N*logN algorithm implementing DFT
* [Number-theoretic transform](https://en.wikipedia.org/wiki/Discrete_Fourier_transform_(general)) as FFT using the same add/sub/mul operations and rotts of 1, but in Galois field

Once you grasped all these topics, you can grab some FFT implementation and convert it to NTT.
