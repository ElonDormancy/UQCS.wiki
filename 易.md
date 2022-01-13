# Introduction

Yi is a universial quantum simulator,which supported to simulate the quantum circuit fastly

# Interface


<p align="center">
    <img src="https://github.com/ElonDormancy/QuantumSimulator/blob/main/doc/Intro_1.png" alt="" width="100%"/>
</p>

---

## Navigation Bar

### Load

Click to load the content of the init qubits and the gate sets

Accepted:content.json

### Save

Click to save the content of the init qubits and the gate sets

Download to default folder:content.json

The format of the json file detailed in appendix

---

### Compile

Click to get the result and the result will present in two ways.

The density matrix and projection probability,and the details of result will discussed below.

### About

Details of the project

## Initialized interface

### rows(Default:3)

Set up the Initialized number of qubits.

### cols(Default:5)

Set up the number of layer which gates implement.

### Start/restart

Clicking after input the parameter of rows and cols,it will generate initialization area.

After you correctly starting the Quantum Simulator,buttons below will be activated

### algorithm

Contains some commonly used quantum algorithms to choose from.

+ Bell State
+ GHZ State
+ Superposition
+ QFT

And the scale of algorithms will depend on the rows you have set up.

## Select quantum gate area

Up to now our simulator supported quantum gate includes

**X,Y,Z,T,S,H**,**CNOT and CRn gate**

Details about the gate discussed in appendix

Garbage can:Drag any gate you want to delete to the Garbage can,the gate will be removed.

Control Gate contains two part

+ Control_dot:The control part decides whether the control gate is applied or not
+ Control_Gate:Like single gate

> The Control gate will only regenerate if both parts of the control gate are deployed to the area below.

## Operating area

<p align="center">
    <img src="https://github.com/ElonDormancy/QuantumSimulator/blob/main/doc/Intro_2.png" alt="" width="100%"/>
</p>

### initialized qubits

Click the qubits to change whether the initialized qubit is \ket{0} or \ket{1}

### Attention

+ Input N to get Ctrl R(n) gate[Before you input N,Ctrl R(n) Gate is locking]
+ Two CNOT gates cannot be in the same column
+ Can't drag single gate onto the control lines

When you drag the CNOT gate,It will forbid you to place the CNOT gate to the columns which has another CNOT gate.

<p align="center">
    <img src="https://github.com/ElonDormancy/QuantumSimulator/blob/main/doc/interface_5.png" alt="" width="60%"/>
</p>


### Group Mode

Group mode works when you want to move some quantum gate collectively.

> The control gate will in the same group automatically.

#### How to turn on the Group Mode？

Ctrl + Left mouse button drag and the selected area of the gate is in its upper left corner,In other words, only the dragged area contains the upper left corner of the gate, and the gate will be selected.

#### Example

<p align="center">
    <img src="https://github.com/ElonDormancy/QuantumSimulator/blob/main/doc/interface_6.png" alt="" width="60%"/>
</p>

<p align="center">
    <img src="https://github.com/ElonDormancy/QuantumSimulator/blob/main/doc/interface_7.png" alt="" width="60%"/>
</p>

The close button in the upper right corner of the area can be clicked to cancel the group.

**At most one group can exist in a area.**

And you can click the move button to move the group.

## Result area


<p align="center">
    <img src="https://github.com/ElonDormancy/QuantumSimulator/blob/main/doc/Intro_3.png" alt="" width="60%"/>
</p>

We provide two form of result:

[Density Matrix](https://en.wikipedia.org/wiki/Density_matrix)

Projection Probability:Take the inner product of each basis vector and the final evolved state.

<p align="center">
    <img src="https://github.com/ElonDormancy/QuantumSimulator/blob/main/doc/interface_8.png" alt="" width="60%"/>
</p>


If you click the view result button you can get the values of the density matrix.[This function is only available when the number of qubits is less than 4]

The corresponding probabilities are displayed when the mouse is moved over the corresponding bar chart.

# Appendix

## The format of the JSON file

```json
{"init_qubits":[],
 "single_gate_sets":[],
 "control_gate_sets":[]}
```

"init_qubits" contains the information of initialized qubits.

"single_gate_sets" contains the information of single gates.

"control_gate_sets" contains the information of control gate.

For example:

<p align="center">
    <img src="https://github.com/ElonDormancy/QuantumSimulator/blob/main/doc/interface_3.png" alt="screenshot of circuit" width="100%"/>
</p>


The content.json is:

```json
{"init_qubits":["0","0","0"],
 "single_gate_sets":
 [{"cols":"0","rows":"0","gateclass":"H"},
  {"cols":"3","rows":"1","gateclass":"H"},
  {"cols":"5","rows":"2","gateclass":"H"}],
 "control_gate_sets":[
  {"ctrl":{"cols":"1","rows":"1","gateclass":"ctrl"},
  "ctrlgate":{"cols":"1","rows":"0","gateclass":"R2"},"order":"-1"},
  {"ctrl":{"cols":"2","rows":"2","gateclass":"ctrl"},
  "ctrlgate":{"cols":"2","rows":"0","gateclass":"R3"},"order":"-2"},
  {"ctrl":{"cols":"4","rows":"2","gateclass":"ctrl"},
  "ctrlgate":{"cols":"4","rows":"1","gateclass":"R2"},"order":"-3"}]}
```

cols:The columns of every gate in the area,in other word, it represents the applied sequence of quantum gates.

rows:The rows of every gate in the area,in other word, it represents which qubit to applied the gate.

gateclass:Types of quantum gates.

---

## Supported quantum gates

And its matrix form shows below

> Nielsen, M.A. and Chuang, I., 2002. Quantum computation and quantum information.


<p align="center">
    <img src="https://github.com/ElonDormancy/QuantumSimulator/blob/main/doc/Matrix_Form.png" alt="" width="50%"/>
</p>

CRn gate: I \otimes Rn

---



