Particle swarm optimization_정리_ko
Pseudo Code 작성법  
http://fistpark.tistory.com/23  

알고리즘_Pseudo Code
주어진 Y값의 Range에 대해 Loop를 돈다.  

    For each value in range(Y값)
    {
        PSO를 호출하고 최적 X값을 찾아서 저장한다
    }

  

http://mnemstudio.org/particle-swarm-introduction.htm  

    Pseudo Code

    For each particle
    {
        Initialize particle
    }

    Do until maximum iterations or minimum error criteria
    {
        For each particle
        {
            Calculate Data fitness value
            If the fitness value is better than pBest
            {
                Set pBest = current fitness value
            }
            If pBest is better than gBest
            {
                Set gBest = pBest
            }
        }
        
        For each particle
        {
            Calculate particle Velocity
            Use gBest and Velocity to update particle Data
        }

