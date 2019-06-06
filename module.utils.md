## API reference to the module `utils`

This module containts various support tools:

Below you find the reference to functions contained in the module. 

* ### weibull_func(t, a, b, alpha)

Return Weibull pdf function $W(t,a,b,\alpha)$ evaluated at t.

    Parameters: 
        $a, b, alpha$

    Input: 
        t: float                            -- value at which function is evaluated
        [a, b, alpha]: list of float        -- parameters

    Returns: 
        f: float                            -- return value


* ### lognorm_func(t, mu, sigma, avg_brnch)

Return value of LogNormal pdf function scaled by avg_brunch $avg_brnch*LN(t,\mu,\sigma)$ evaluated at t.
    
    Input: 
        t: float                                -- value at which function is evaluated
        [mu, sigma, avg_brnch]: list of float   -- parameters

    Output: 
        f: float                                -- return value
    

* ### get_timeseries_from_tree(tree)

Get time series of comments arrival from the discussion tree.
    
    Input: 
        tree: nx.Graph()                -- discussion tree
    
    Output: 
        timeline: list of floats        -- time series from tree

* ### truncate_tree_by_time(tree, truncate_time, root = None)

Truncate the tree at the given time `truncate_time`.
    
    Input: 
        tree: nx.Graph()        -- discussion tree
        truncate_time: int      -- truncation time
    
    Output: 
        nx.Graph()              -- return tree

* ### truncate_tree_by_size(tree, truncate_size, root = None)

Truncate the tree at the given size `truncate_size`.
    
    Input: 
        tree: nx.Graph()        -- discussion tree
        truncate_size: int      -- truncation size
    
    Output: 
        nx.Graph()              -- return tree

* ### relabel_nodes_to_int(tree)

Return the tree with relabelled nodes as integers. Time stamps of the node creation will be shifted by the creation time of the root. Creation time of the root node becomes 0.

    Input:
        tree: nx.Graph()    -- discussion tree

    Output:
        nx.Graph()          -- return tree

* ### get_root(tree:'nx.Graph')
 
 Find the root of the discussion tree. If the tree does not contain a root, returns `None`.
    
    Input: 
        tree: nx.Graph()        -- discussion tree
    
    Output: 
        nx.node()               -- node

* ### extract_comment_arrival_times(tree, root=None)

Given the discussion tree and its root, output the sorted list of comment arrival times to the root.
    
    Input: 
       tree: nx.Graph()                                -- discussion tree
    
    Output: 
        root_arrival_times: list of floats             -- comment arrival times to the root
        comment_arrival_times: list of floats          -- comment arrival times to other comments.

* ### hawkes_loglikelihood(time_series, root_parameters, offspring_params)

Return loglikelihood of the given timeseries to be from Hawkes model with given root commenting process parameters and parameters of further commenting process.
    
    Input:
        time_series: list of floats             -- given time series to test
        root_parameters: list([a, b, alpha])    -- parameters for the root commenting process
        offspring_params: list([mu, sigma])     -- parameters for the further commenting process
    
    Output:
        logL: float -- loglikelihood value
