Welcome to the jdk11u-fast-startup-incubator wiki!

## Development
PR plays the main role in our development. Any PR should be properly reviewed (at least ONE reviewer, probably more for non-trivial patches) before merging. We expect to have an automatic CI process in the future. Whenever a PR is submitted, it carries out the simplest build (even tier1 tests).

## Release cycle
We have prepared a pipeline to build/test/package fast-startup-incubator. It automatically fetches the latest code and builds a JDK artifact for this project. You could find it from http://ci.dragonwell-jdk.io/job/build-scripts/job/jobs/job/jdk11u/job/jdk11u-linux-x64-fast_startup/ . All released artifacts can also be found in that place. 

## Milestone
We have drafted the first feasible milestone. Please feel free to add milestones that not documented on this page if you think it's indeed necessary! You can also remove/edit it if you think it is not clear.
+ General class pre-initialization
  - Preliminary Backports for future general pre-initialization work.
  - Apply @jiangli's [initial prototype](http://cr.openjdk.java.net/~jiangli/Leyden/general_class_pre_initialization_core_mechanism/general_class_pre_init_patch_1) and additional changes & enhancements based on 2).
  - Moreover, support pre-initializing classes which are specified by users via a class list file. This provides the functionality of specifying a class list of safe classes, it works as starting points for future static analyzer tool.
+ A static analyzer for identifying unsafe classes that can not be used for pre-initialization
  - Feed a class list(-XX:DumpedLoadedClassList) to the static analyser, whose `<clinit>()` methods are entry points of pre-initialisation safety analysis
  - Based on pre-initialisation safety analysis, generate safe class list for VM side.
+ AOT
  - Leveraging class pre-initialization to: 
      - optimize static calls  
      - remove redundant class initialization check