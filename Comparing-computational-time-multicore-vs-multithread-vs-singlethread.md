Simulação 200 passos (de 800 a 1000) sem nenhum plot

	N = 3208 (na verdade, não, porque vários deles foram definidos como parede)

1) cores = 4; backend="" (processes)
	real	0m28.844s
	user	0m47.195s
	sys	0m6.703s

2) cores = 4; backend="threading"
	real	0m25.750s
	user	0m14.546s
	sys	0m1.649s

3) cores = 1; backend="threading"
	real	0m9.432s
	user	0m8.968s
	sys	0m0.053s

	real	0m9.395s
	user	0m8.810s
	sys	0m0.055s


4) Sem usar delayed (singlecore convencional)
	real	0m10.747s
	user	0m9.406s
	sys	0m0.061s

	real	0m9.102s
	user	0m8.787s
	sys	0m0.059s

	real	0m9.374s
	user	0m8.917s
	sys	0m0.050s

5) cores=1; backend="threading"; realtimePlot=True
	real	0m23.740s
	user	0m21.163s
	sys	0m0.207s

	real	0m24.467s
	user	0m21.112s
	sys	0m0.241s


====================

Simulação 200 passos (de 800 a 1000) sem nenhum plot

	N = 3208 (raio bem menor, N mais perto da realidade)

1) cores = 4; backend="" (processes)


2) cores = 4; backend="threading"


3) cores = 1; backend="threading"


4) Sem usar delayed (singlecore convencional)


5) cores=1; backend="threading"; realtimePlot=True

