You can add a new example lake that is automatically run using updated GLM-AED code.  

1. Add lake directory to `glm-examples` subdirectory.  The directory of the lake can not have spaces in the name.
2. Add configuration and driver files to the new lake directory.  In the glm3.nml, be sure that the output.nc and lake.csv are written to an output subdirectory.
3. Add lake to the github action file `glm-aed/.github/workflows/compile.yml`.  You should add it after the other example lakes. Here is an example:
```
      - name: run GLM Lake Alex
        run: |
          cd glm-examples/LakeAlexandrina
          $GITHUB_WORKSPACE/glm-source/GLM/glm
 ```         
5.  Update `.gitignore` to include the output.nc file from the new example.  For example this is the line that should be added for LakeAlexandrina:

```
glm-examples/LakeAlexandrina/output/output.nc
```

6. Add plotting of lake output to `glm-aed/glm-examples/example_lakes.Rmd`.  Use the plotting code for the other lakes as a template.

