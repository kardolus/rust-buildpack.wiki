# TODO 
- Create the buildpack and push a simple app (PWS doesn't allow creating buildpacks)

# Questions
- Does the shim work for non-bionic stacks?
- Is it mandatory to have the vendor directory? What is its purpose?
- How can I create a short feedback loop in which I test `RunLifecycleDetect()` 

# Currently stuck here
```
   -----> Installing us.kardol.buildpacks.rust 0.0.1
          Download [https://github.com/kardolus/rust-cnb/releases/download/v0.0.1/rust-cnb-0.0.1.tgz]
   -----> Running go build finalize
   /tmp/buildpackdownloads/4dc17e3779fa4392065f6f64ad927c6f ~
   ~
   -----> Installing v3-detector 0.0.2
          Download [https://buildpacks.cloudfoundry.org/dependencies/v3-detector/v3-detector-00b2a143-9f244b69.tgz]
          **ERROR** Failed finalize step: failed to run V3 detect: exit status 6
   Failed to compile droplet: Failed to run finalize script: exit status 1
   Exit status 223
   Cell 46298d9d-6991-4c73-a8db-0d7e8d50214d stopping instance 689873c7-5645-4eb8-8618-d035be34c985
   Cell 46298d9d-6991-4c73-a8db-0d7e8d50214d destroying container for instance 689873c7-5645-4eb8-8618-d035be34c985
Error staging application: App staging failed in the buildpack compile phase
FAILED
```
