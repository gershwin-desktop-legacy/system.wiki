Welcome to the system wiki!

## Procedure to update all git sub-modules to latest versions

**DELETE YOUR REPO AND START FRESH DO NOT ATTEMPT TO BUILD BEFORE DOING THIS!!**

`git clone git@github.com:gershwin-os/system.git --recurse-submodules`
`git branch update-submodules`
`git checkout update-submodules`
`git submodule update --recursive --remote`
`git add .`
`git commit -m "Updated submodules to latest versions"`
`git push origin update-submodules`

Now create a pull request and ensure CI passes.  Delete the update-submodules branch when changes are merged.