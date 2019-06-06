# API reference for module `generation`

This module provides tools for generation of the specific non-homogeneous Poisson processes and Hawkes discussion tree. Below you find the reference to functions contained in the module.

### weibull_poisson_times(a, b, alpha, T=None, limit_size=None, start_time = 0.0)

Generate arrival times of Poisson process with Weibull intensity. $ \sum_{\forall i}{x_i^{2}} $ Thinning algorithm of Lewis and Shedler [1979] was implemented.

    Two stopping conditions are implemented:

    'T': fixed time interval for generation - when the next arrival time overpasses T, 
    the generation stops;
    'limit_size': max number of arrivals in the generation - when the number of arrivals hits limit_size, 
    the generation stops.

    Input: 
        a: float                -- parameter; it is equal to the average number of comments to the root
        b: float                -- parameter; it represents a time scale of the generation process
        alpha: float            -- parameter; it is responsible for the shape of the Weibull pdf 
        T: float                -- stop condition; max duration of comment generation 
        limit_size: float       -- stop condition; max number of the generated comment arrival times

    Output: list of arrival times

### lognormal_poisson_times(mu, sigma, avg_brnch, T=None, limit_size=None, start_time = 0.0)

Generate arrival times of Poisson process with LogNormal intensity. Thinning algorithm of Lewis and Shedler [1979] was implemented.

    Two stopping conditions are implemented:

    'T': fixed time interval for generation - when the next arrival time overpasses T, 
    the generation stops;
    'limit_size': max number of arrivals in the generation - when the number of arrivals hits limit_size, 
    the generation stops.

    Input: 
        mu, sigma: float            -- parameters of LogNormal pdf
        avg_brnch: float            -- average branching number - constant multiplier of the intensity, 
        T: float                    -- time interval for generation, 
        limit_size: int             -- max size of the tree

    Output: 
        list of arrival times
    
