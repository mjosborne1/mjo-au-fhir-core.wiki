### Steps to make changes to the fork, create a new branch and merge

mjo-au-fhir-core is a fork of [au-fhir-core](https://github.com/hl7au/au-fhir-core)

In mjo-au-fhir-core root folder

      git remote add upstream https://github.com/hl7au/au-fhir-core
      git fetch upstream
      git checkout master
      git merge upstream/master
      git push origin master
      git branch new-branch-name
      git checkout new-branch-name

Work on the branch
run a build
test the build
