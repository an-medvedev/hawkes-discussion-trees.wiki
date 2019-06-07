## API reference to the module `inference`

This module provides tools to fit the Hawkes branching process given the comment arrival times to the root and to other comments. Please use `get_comment_arrival_times()` from `module.utils` to obtain the corresponding times.

Below you find the reference to functions contained in the module. 

* ### inference.mu(root_comment_arrivals, initial_guess = [50, 500, 1.8])

Returns parameters of the $\mu(t)$ function given the comment arrival times to the root.
 
!!  For now $\mu(t)$ is hard-coded to be scaled Weibull pdf  !!
    
    Input: 
    	root_comment_arrivals: list of floats
    	initial_guess: list of floats [a,b,alpha]
    
    Output: 
    	parameters: [a,b,alpha]

* ### inference.phi(other_comment_arrivals, initial_guess = [4,2])

Returns parameters of the $\phi(t)$ function given the comment arrival times to other comments. 
    
!!  For now $\phi(t)$ is hard-coded to be scaled LogNormal pdf  !!
    
    Input: 
    	other_comment_arrivals: list of floats
   		initial_guess: list of floats [mu, sigma]
    
    Output: 
    	parameters: [mu, sigma]

* ### inference.avg_branching(root_comment_arrivals, other_comment_arrivals)

Returns average branching number estimation from data. 
    
    Input: 
    	root_comment_arrivals: list of floats
    	other_comment_arrivals: list of floats
    
    Output: 
    	avg_brnch: float

 