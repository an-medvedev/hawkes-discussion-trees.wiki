Generate arrival times of Poisson process with Weibull intensity. Thinning algorithm of Lewis and Shedler [1979] was implemented.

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