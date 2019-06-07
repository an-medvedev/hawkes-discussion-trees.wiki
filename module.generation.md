## API reference for module `generation`

This module provides tools for generation of the specific non-homogeneous Poisson processes and Hawkes discussion tree. Below you find the reference to functions contained in the module.

* ### generation.weibull_poisson_times(a, b, alpha, T=None, limit_size=None, start_time = 0.0)

Generate arrival times of Poisson process with Weibull intensity.  Thinning algorithm of Lewis and Shedler [1979] was implemented.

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

* ### generation.lognormal_poisson_times(mu, sigma, avg_brnch, T=None, limit_size=None, start_time = 0.0)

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
    
* ### generation.hawkes_comment_tree(root_params, offspring_params, T_root, T_comments, limit_tree_size=None, limit_root_size=None, limit_comments_size=None)

Generate the Hawkes branching comment tree. By now only with Weibull root intensity and LogNormal intensity for offsprings. 

    Four stopping conditions are implemented:

        'T_root': fixed time interval for generation of comments to the root - when the next arrival time overpasses 
                T_root, the generation stops;
        'T_comments': fixed time interval for generation of comments to other comments - when the next arrival 
                time overpasses T_comments, the generation stops;
        'limit_tree_size': max number of arrivals of comments - when the number of comemnts hits limit_tree_size, 
                the generation stops.
        'limit_root_size': max number of comments to the root;
        'limit_comments_size': max number of comments to any another comment.
    
    Input: 
        root_params: list([a, b, alpha])     -- parameters for the root commenting process
        offspring_params: list([mu, sigma])  -- parameters for the commenting process of other comments
        T_root: float                        -- stop condition; max duration of comment generation to the root
        T_comments: float                    -- stop condition; max duration of comment generation to other comments
        limit_tree_size: int                 -- stop condition; max total number of comments in the tree
        limit_root_size: int                 -- stop condition; max number of extra comments to the root
        limit_comments_size: int             -- stop condition; max number of comments to any another comment
    
    Output: 
        g: nx.Graph()                        -- generated tree
        _: bool                              -- whether the generated tree did not exceed the limit_tree_size
    
* ### generation.continue_hawkes_comment_tree(given_tree, start_time, root_params, offspring_params, T_root, T_comments, limit_tree_size=None, limit_root_size=None, limit_comments_size=None):

Given an initial subtree of a discussion, generate the rest of tree using Hawkes branching process with inferred parameters. Same stopping conditions as in `hawkes_comment_tree()`. 

!!  It is important here that node ids are integers. Use function `relabel_nodes_to_int(tree)` to obtain such labelling  !!

    Input:
        given_tree: nx.Graph()               -- initial subtree, from which to start generation
        start_time: float                    -- absolute time from which generation starts
        root_params: list([a, b, alpha])     -- parameters for the root commenting process
        offspring_params: list([mu, sigma])  -- parameters for the commenting process of other comments
        
        T_root: float                        -- stop condition; max duration of comment generation to the root
        T_comments: float                    -- stop condition; max duration of comment generation to other comments
        limit_tree_size: int                 -- stop condition; max total number of comments in the tree
        limit_root_size: int                 -- stop condition; max number of extra comments to the root
        limit_comments_size: int             -- stop condition; max number of comments to any another comment

    Output:
        g: nx.Graph()                        -- generated tree
        _: bool                              -- whether the generated tree did not exceed the limit_tree_size
    