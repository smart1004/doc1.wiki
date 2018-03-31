Particle swarm optimization  

https://blog.naver.com/ilustion/220298629469  optimization  


https://en.wikipedia.org/wiki/Particle_swarm_optimization
 
In computer science, particle swarm optimization (PSO) is a computational method that optimizes a problem by iteratively trying to improve a candidate solution with regard to a given measure of quality. It solves a problem by having a population of candidate solutions, here dubbed particles, and moving these particles ...


한글로 자료가 존재한다  
Particle swarm optimization (입자 군집 최적화) [algorithm]  
http://egloos.zum.com/incredible/v/4731015  

https://blog.naver.com/3rr0r/120122711596  

가장 중요한 점은 입자(새 한 마리, paticle, 후보해)의 운동은 무리, 군집(swarm)의 정보를 적극적으로 이용한다는 점이다. 


References

Default parameters follow:

Clerc, M. et al. (2010) http://www.particleswarm.info/standard\_pso\_2007.c except when type is “SPSO2011” in which case the differences described in Clerc, M. (2011) http://www.particleswarm.info/SPSO\_descriptions.pdf apply. Notice that the SPSO 2011 implementation does not include any of the bells and whistles from the implementation by M. Clerc et al. and effectively only differes from the SPSO 2007 implementation in the default swarm size, how velocities are initiated and the update of velocities/positions which in the SPSO 2011 implementation are invariant to rotation.

The gradual change of w and clamping the maximal velocity is described in:

Parsopoulos, K.E. and Vrahatis M.N. (2002) Recent approaches to global optimization problems through Particle Swarm Optimization. Natural Computing 1: 235-306.

The restart (provided through reltol) is similar to:

Evers G.I. and Ghalia M.B. Regrouping Particle Swarm Optimization: A New Global Optimization Algorithm with Improved Performance Consistency Across Benchmarks. http://www.georgeevers.org/RegPSO.pdf

The hybrid approach is similar to:

Qin J., Yin Y. and Ban X. (2010) A Hybrid of Particle Swarm Optimization and Local Search for Multimodal Functions. Lecture Notes in Computer Science, Volume 6145/2010, 589-596, DOI: 10.1007/978-3-642-13495-1_72

---
pdf  
Using particle swarm optimization to search for locally D ... - arXiv  
https://arxiv.org/pdf/1602.02187  
이 페이지 번역하기
J Lukemire 저술 - ‎2016 - ‎관련 학술자료
2016. 2. 9. - use of particle swarm optimization (PSO) to search for locally D-optimal designs for generalized linear models with ..... The model of interest is logit(µ) = β0 + β1x1 + β2x2 with x1,x2 ∈ [−1,1] and β0,β1,β2 ∼ U(−3,3). Our procedure is to first apply PSO to obtain 1000 designs. The parameters for PSO were.