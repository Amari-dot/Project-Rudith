# Project-Rudith

This is the official documentation for Project Rudith

# Rough-Outline
The plan for the implmentation is to make Voice to Speech AI that users can communicate offline with.

We will need find/implement  a model that can capture voice quickly,

We will need to find/implement a model that can translate voice to text 

We will then feed that text input through a large learning language model to run

We will then need a model to also buffer the output of the LLM.


# Workflow

The workflow we should use is:
feature -> staging -> production
The feature branch is made by the person making the code contribution
The staging branch is the branch used to test before we go to production
The production branch is the actual codebase used by users

# Diagram

