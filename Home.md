*Simple NPU* is a host compiled simulation model of a network processor with support for the P4 runtime environment. 

# Introduction:

The simple npu model proposed here only models a subset of modules and functionality implemented in actual network processors, Typically system level design in EDA starts from a high level functional model usually written in a SDL with a sufficient high level of abstraction, with timing annotation being introduced later into the model usually after functional validation of the model. 

This is where the pfpsim framework comes to aid a designer by providing meaningful modelling abstractions that allow to simplify the workflow of developing a model. 

### Core Concepts
- [SystemC](https://en.wikipedia.org/wiki/SystemC)
- [Transaction-Level Modelling (TLM)](https://en.wikipedia.org/wiki/Transaction-level_modeling)
- [Forwarding plane](https://en.wikipedia.org/wiki/Forwarding_plane)
- [Forwarding Architecture Description Language (FAD)](#Todo)
- [PFPSIM Workflow](https://github.com/pfpsim/PFPSim)
- [P4](https://github.com/p4lang)

---

#Overview of Model SubSystems
![NPU-Fig](https://cloud.githubusercontent.com/assets/2020096/15341417/8cac3400-1c5c-11e6-9ea1-dee6014cfb41.PNG)
