Simulação 200 passos (de 800 a 1000) sem nenhum plot

    Arquivo = simulation_RADIUS0.0008_DT0.0001_ETILDE800.0_GAMMAR200.0_GBPMGAMMA4e-05_N423/step800
    N = 423

1) cores = 4; backend on default (multiprocess)

    real	0m26.048s
    user	0m44.862s
    sys	0m7.096s

2) cores = 4; backend="threading"

    real	0m29.849s
    user	0m7.159s
    sys	0m0.731s

3) cores = 1; backend="threading"

    real	0m5.430s
    user	0m4.498s
    sys	0m0.098s

======

Simulação 200 passos (de 800 a 1000) sem nenhum plot

    Arquivo = simulation_RADIUS0.0008_DT0.0001_ETILDE800.0_GAMMAR200.0_GBPMGAMMA4e-05_N593/step800
    N = 593

1) cores = 4; backend default

    real	0m25.598s
    user	0m46.037s
    sys	0m6.423s

2) cores = 4; backend="threading"

    real	0m22.318s
    user	0m9.899s
    sys	0m0.974s

3) cores = 1; backend="threading"

    real	0m6.724s
    user	0m6.274s
    sys	0m0.052s

======

6000 particles; 100 steps

1) cores = 4; multicore

    real	0m16.677s
    user	0m40.661s
    sys	0m2.524s

2) cores = 4; multithread

    real	0m54.164s
    user	0m49.996s
    sys	0m4.284s

3) singlecore

    real	0m33.105s
    user	0m32.516s
    sys	0m0.067s