# Background
The hotspot [Caching Java Heap Objects](https://wiki.openjdk.java.net/display/HotSpot/Caching+Java+Heap+Objects) feature was introduced in OpenJDK 12 by [JDK-8202035 (Archive the set of ModuleDescriptor and ModuleReference objects for observable system modules with unnamed initial module)](https://bugs.openjdk.java.net/browse/JDK-8202035). The framework provided capabilities for pre-initializing a limited set of static fields in JDK classes with pre-populated & archived Java heap objects. The work was built on top of [JEP 250: Store Interned Strings in CDS Archives](https://bugs.openjdk.java.net/browse/JDK-8059092) (implemented in JDK 9).

# Limitations of the Current OpenJDK Heap Archiving Feature
While the heap archiving feature could be used to speed up runtime execution by bypassing bytecode executions for pre-initialized static fields, the mechanism has limitations:

* Can only be applied to pre-initialized individual static fields.
  * The static fields must be from JDK classes.
  * The list of the fields are hard-coded in the VM.
  * Requires modifying the class static initializer to call `VM.initializeFromArchive` method (see example code below).
* Cannot be applied at class level for pre-initialization.
* Cannot not be applied to application classes or application static fields.

```
static final class ListN<E> extends AbstractImmutableList<E>
           implements Serializable {
       static @Stable List<?> EMPTY_LIST;
       static {
           VM.initializeFromArchive(ListN.class);
           if (EMPTY_LIST == null) {
               EMPTY_LIST = new ListN<>();
           }
       }
...
```

# General Class Pre-Initialization Overview
Java Class Pre-resolution and Pre-initialization proposed a design for general class pre-initialization:

* Pre-initialize a selected class fully ahead-of-time and preserve all initialized static values within the class mirror object (the j.l.Class instance representing the class) if all static fields within the class are suitable for pre-initialization.
* Partially pre-initialize targeted static field(s) ahead-of-time and record the initialized values separately from the mirror object, if some static fields within the class are not suitable for pre-initialization.
* Use annotation to guide pre-initialization.

In Google JDK 11, we have implemented the design internally.

# Open Source & UpStream Plan
The general class pre-initialization design has been proposed in the OpenJDK community by JDK-8233887. The design documentation and outlines have been disclosed publicly in OpenJDK. Alibaba engineers approached Google for questions regarding the feature and expressed interests for collaboration in 2020.

After public discussions in OpenJDK discuss@openjdk.java.net mailing list and Eclipse foundation (via slack), an Eclipse Adoptium Incubator project was created. The project was aimed for open sourcing Google’s Java class pre-initialization feature, and public collaborations on static analysis tool, etc. The open sourcing and collaboration work have been occurring in the adoptium/jdk11u-fast-startup-incubator github repository since mid-2021.

Following are the outlines of the milestones (additional future work may not be included in the current outline):

## Phase I: Development
1. Backport necessary patches from newer JDK version
2. Open sourcing Google feature via Eclipse Adoptium Incubator project
 - CDS Parallel Dumping
 - Set state to 'linked' after an archived class is restored at runtime.
3. Public collaborations on:                                         
 - Enhancement & bug fixes of the existing clas pre-init core mechanism                                                    
 - Static analyzer for safeguarding

### Notes
Google's open source work has started in 2021, see [jdk11u-fast-startup-incubator](https://github.com/adoptium/jdk11u-fast-startup-incubator/pulls?q=is%3Apr+is%3Aclosed). The current plan is to open source all class-initialization related Google patches by early 2022. Alibaba has been working with the Graal community (e.g. [https://github.com/oracle/graal/issues/3418](https://github.com/oracle/graal/issues/3418)) on the static analyzer part. (Alibaba, please provide detailed plan and timeline for making the static analyzer as a stable tool. Please add links to any design docs that are available.)

### Estimates
* Complete open sourcing Google’s feature around Jan 2022.
* Static analyzer available
  - Open source Graal based static analysis capabilities(PointsTo Analysis) - by the end of February
  - On top of this, add the ability to do pre-initialization analysis - be ready in May
* Resolve any issues in pre-init core mechanism discovered by broad usages - by mid 2022(?) 

## Phase II: Upstream as an OpenJDK JEP proposal

The plan is to follow OpenJDK JEP process for design discussions and code reviews for the general class pre-initialization work, potentially as a sub-project of the project [Leyden](https://mail.openjdk.java.net/pipermail/discuss/2020-April/005429.html). JEP helps reach a broader community for feedback. 

Both the core pre-initialization mechanism and static analyzer parts should be discussed to form a complete solution. Separate JEPs could be proposed for the two components.

### Estimates
The initial JEP process for the pre-init core mechanism will start after open sourcing all Google patches.
Currently, there is no estimate on the JEP completion date due to the complexity of general class pre-initialization.

