	> newVector=rep(0,10)
	> newVector
	 [1] 0 0 0 0 0 0 0 0 0 0
	> class(newVector)
	[1] "numeric"
	
	> newVector=rep(1.1,10)
	> newVector
	 [1] 1.1 1.1 1.1 1.1 1.1 1.1 1.1 1.1 1.1 1.1
	> class(newVector)
	[1] "numeric"
	
	> newVector=rep(TRUE,10)
	> newVector
	 [1] TRUE TRUE TRUE TRUE TRUE TRUE TRUE TRUE TRUE TRUE
	> class(newVector)
	[1] **"logical"**

	> myvector=c(1,2,3)
	> myvector
	[1] 1 2 3


	# Vector addition
	> vector1=rep(10,10)
	> vector1
	 [1] 10 10 10 10 10 10 10 10 10 10
	> vector2=rep(20,10)
	> vector2
	 [1] 20 20 20 20 20 20 20 20 20 20
	> vector1+vector2
	 [1] 30 30 30 30 30 30 30 30 30 30

	 # Vector multiplication
	> vector1*vector2
	 [1] 200 200 200 200 200 200 200 200 200 200

	# Vector division
	> vector1/vector2
	 [1] 0.5 0.5 0.5 0.5 0.5 0.5 0.5 0.5 0.5 0.5