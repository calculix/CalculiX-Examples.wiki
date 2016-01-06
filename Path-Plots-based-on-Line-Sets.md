# Path Plots Along Sets of Lines or Combined Lines
 
The implementation of this feature has been sponsored by [Fachhochschule Brandenburg](www.fh-brandenburg.de).
In previous versions of CGX, path plots could be defined only using sequences of nodes, which had to be specified explicitly using the `seq` command or it's interactive counterpart `qseq`. This did not allow to automatically create path plots for variable mesh densities.

Now it is ppssible to sample the currently displayed result entity along a line or a combined line.

    graph <set> +|-

`<set>` contains a single line or combined line, the sign indicates the sampling direction.