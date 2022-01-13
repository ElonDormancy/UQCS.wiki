# Install

```
.
└───main.py
└───SingleGate.py
└───ControlGate.py
└───SingleGateSets.py
└───Init_State.py   
└───plot_quantum_circuit.py
└───Qcircuit_Port.py
└───JSON_Port.py
└───content.json
```

content.json is exported by the YI saving

And in the `main.py`

```python
from plot_quantum_circuit import plot_quantum_circuit
from Init_State import init_vector
import matplotlib.pyplot as plt
from JSON_Port import read_json,Apply_Gate_Sets
from Qcircuit_Port import Qcircuit_plot,write_output
```

> [Numpy](https://numpy.org/) needs to be installed in advance

# Usage

```python
cir = []
qubits,gate_sets = read_json("./content.json")
q = init_vector(qubits)
write_output(Qcircuit_plot(qubits,gate_sets),"main.tex")
q,cir = Apply_Gate_Sets(q ,gate_sets)
print(q)
fig,ax = plot_quantum_circuit(qubits,cir)
plt.show()
```

And the result will show in the form of pictures and [qcircuit](https://ctan.org/pkg/qcircuit?lang=en) code.

For example:Quantum Fourier Transform of 8 qubits

YI:

![QFT_8](https://github.com/ElonDormancy/QuantumSimulator/blob/main/doc/QSCYI/QFT_8.png)

`plot_quantum_circuit(qubits,cir)`

![QFT_8_pqc](https://github.com/ElonDormancy/QuantumSimulator/blob/main/doc/QSCYI/QFT_8_pqc.png)

Qcircuit:

![QFT_8_qc](https://github.com/ElonDormancy/QuantumSimulator/blob/main/doc/QSCYI/QFT_8_qc.png)