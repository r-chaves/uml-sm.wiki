# Who are the users?
I'm doing this for me, so the primary user is me. But, let's generalize a bit.
1. Architect / SW Lead - This user architects and designs software, but does not necessarily do the implementation work.
2. Developer - This user may do some detailed design work, but is primarily involved with implementation.
3. QA / Tester - This user is responsible for verifying that software correctly implements its requirements.
4. SCM / DevOps - This user builds and deploys software.

# What are the user needs?
## Architect / SW Lead user (UN-Arch-xxx)
1. Architects want to use an industry-standard formalism for expressing state-based behaviors (state machines).
1. Architects want to describe the machine's behavior without having to consider the visual representation of the model.
1. Architects want to examine the changes between versions of a state machine.
1. Architects want to verify state machine models (i.e. design review).
1. Architects want to compare a described model to an executable model for the purposes of determining if the design and implementation match.

## Developer user (UN-Dev-xxx)
1. (Same as UN-Arch-1)
1. (Same as UN-Arch-2)
1. (Same as UN-Arch-3)
1. Developers want to easily transform state machine models into executable code for a particular state machine framework.
1. Developers want to work on a variety of platforms in a variety of build environments.
1. Developers want to choose between multiple implementation frameworks depending on requirements and constraints.

## QA / Tester user (UN-QA-xxx)
1. Testers want to verify that the behavior of executable models meets the software requirements.

## SCM / DevOps (UN-SCM-xxx)
1. SCM users want to ensure that the correct software is being deployed.

