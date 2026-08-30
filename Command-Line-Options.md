GLM accepts the following commandline options :

       --help  : show list of commandline options
       --version : show the model version and exit

       --nml <nmlfile> : get parameters from nmlfile

       --xdisp : display temp/salt and selected others in x-window (using plots.nml)
       --xdisp <plotsfile> : like --xdisp, but use <plotsfile> instead of plots.nml
       --no-gui : disable the graphical display

       --saveall : save plots to png files
       --save-all-in-one : save all plots to png file
       --save-all-in-one <destfile> : save all plots to png file <destfile>

       --quiet   : less messages
       --quiet <level> : set quiet level (1-10)

       --debug   : enable debugging output
       --dbgmix  : enable mixing-specific debugging output

Note that the plotting options (`--xdisp`, `--saveall`, `--save-all-in-one`) are only available
in builds compiled with plotting support.

If `--nml` is not given, GLM looks for `glm4.nml`, then `glm3.nml`, then `glm2.nml` in the
working directory — see
[the GLM configuration file](https://github.com/AquaticEcoDynamics/glm-aed/wiki/The-GLM-configuration-file).
