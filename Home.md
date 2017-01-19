![http://teyjus.cs.umn.edu/images/logo-small.png](http://teyjus.cs.umn.edu/images/logo-small.png)

The _Teyjus_ system is an efficient implementation of the higher-order logic
programming language [Lambda Prolog](http://www.lix.polytechnique.fr/Labo/Dale.Miller/lProlog/). The main strength of _Lambda Prolog_, a language
developed by Dale Miller and Gopalan Nadathur, is the support it
offers for what is known as lambda tree syntax, a new and effective
way to view the structure of complex syntactic objects such as types,
formulas, proofs and programs. _Lambda Prolog_ provides this support by
using lambda terms as data representation devices and by including
primitives for probing such terms in logically meaningful ways. The
new features present in the language raise several implementation
challenges that have been addressed in collaborative work between
Nadathur and his students and colleagues. The name "Teyjus" actually
stands both for a project and for a class of compiler and
virtual machine based realizations of _Lambda Prolog_ arising from the research carried out within this project.
Underlying the most recent version of the _Teyjus_ system is a
new and significantly improved virtual machine that has been designed by
Xiaochu Qi as part of her doctoral dissertation work
at the University of Minnesota. This virtual machine extensively
exploits a special form of higher-order unification known as pattern
unification.
## Acknowledgments ##

Support for the work reported on this page and for the development of facilities that are available through it has been provided primarily by the National Science Foundation under the grant CCF-0429572. This work is a continuation of earlier research funded by the NSF grants CCR-8905825, CCR-9208465, CCR-9596119, CCR-9803849 and CCR-0096322. Opinions, findings and conclusions or recommendations that are manifest in this material are those of the project participants and do not necessarily reflect the views of the NSF.

## Wiki Contents ##

* About Teyjus
  * [Teyjus - An Implementation of Lambda Prolog](/teyjus/teyjus/wiki/AboutTeyjus)
  * [A Brief Description of Lambda Prolog](/teyjus/teyjus/wiki/LambdaProlog)
  * [Special Characteristics of the Teyjus Implementation](/teyjus/teyjus/wiki/TeyjusSpecials)
  * [About the Name "Teyjus"](/teyjus/teyjus/wiki/TheName)
  * [People Involved in the Project](/teyjus/teyjus/wiki/PeopleInvolved)
  * [Contacting the Authors](/teyjus/teyjus/wiki/ContactingTheAuthors)
  * [Acknowledgement of Grant Support](/teyjus/teyjus/wiki/ProjectSupport)
* [A Tutorial Introduction to Programming using the Teyjus System (to be done)](/teyjus/teyjus/wiki/QuickStart)
  * [Literature](/teyjus/teyjus/wiki/Literature)
* [An Overview of the Teyjus System](/teyjus/teyjus/wiki/SystemOverview)
  * [A Manual for the Teyjus Implementation of Lambda Prolog](/teyjus/teyjus/wiki/TeyjusManual) (just a set of links)
  * [An Overview of the Virtual Machine Underlying Teyjus](/teyjus/teyjus/wiki/AbstractMachine)
  * [The Structure of Teyjus Programs](/teyjus/teyjus/wiki/ProgramStructure)
  * [The Syntax of Teyjus Programs](/teyjus/teyjus/wiki/TeyjusPrograms)
    * [The Characterization of Tokens](/teyjus/teyjus/wiki/TeyjusTokens)
    * [The Structure of a Signature File](/teyjus/teyjus/wiki/SigSyntax)
    * [The Structure of a Signature File](/teyjus/teyjus/wiki/SigSyntaxRenaming) (obsolete entry?)
    * [The Structure of a Module File](/teyjus/teyjus/wiki/ModSyntax)
    * [The Structure of a Module File](/teyjus/teyjus/wiki/ModSyntaxRenaming) (obsolete entry?)
    * [Matching a Module with a Signature](/teyjus/teyjus/wiki/SigMatching)
    * [Signature Annotations to Control Predicate Definitions](/teyjus/teyjus/wiki/SigAnnotation)
    * [Builtin Sorts and Type Constructors, Constants and Predicates](/teyjus/teyjus/wiki/TeyjusBuiltins) (just lists child pages, suggesting removal)
    * [Builtin Sorts and Type Constructors](/teyjus/teyjus/wiki/SortsAndTypeConstructorsBuiltin)
    * [Logical Constants and Primitive Goals](/teyjus/teyjus/wiki/LogicalConsts)
    * [Pervasive Constants](/teyjus/teyjus/wiki/PervasiveConstants)
    * [Builtin Comparison Predicates](/teyjus/teyjus/wiki/ComparisonPreds)
    * [Input/Output and other Side Effecting Predicates](/teyjus/teyjus/wiki/IoPreds)
* [How to Run Teyjus](https://github.com/teyjus/teyjus/wiki/Invoking)
   * [Debugging Aids for Teyjus](https://github.com/teyjus/teyjus/wiki/DebuggingHints)
* [Build Overview](https://github.com/teyjus/teyjus/wiki/BuildOverview)
   * [Building Teyjus on Windows using the Cygwin Toolchain](https://github.com/teyjus/teyjus/wiki/CygwinBuild) 
   * [Building Teyjus on Windows using the Microsoft Toolchain](https://github.com/teyjus/teyjus/wiki/MicrosoftBuild)
   * [Building Teyjus on Linux and Similar Operating Systems](https://github.com/teyjus/teyjus/wiki/LinuxBuild)
   * [Teyjus Makefiles](https://github.com/teyjus/teyjus/wiki/TeyjusMakefiles)
* [Examples of Teyjus (Lambda Prolog) Programs](https://github.com/teyjus/teyjus/wiki/Examples)
   * [Manipulating Formulas](https://github.com/teyjus/teyjus/wiki/ManipulatingFormulas)
   * [Manipulating Programs](https://github.com/teyjus/teyjus/wiki/ManipulatingPrograms)
   * [An Interactive Theorem Prover](https://github.com/teyjus/teyjus/wiki/TheoremProver)
