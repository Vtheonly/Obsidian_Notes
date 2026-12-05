# GRU memory and update gate

A GRUCell updates a hidden state using the current input x and previous state h. In PyTorch notation:
$$r=\sigma(W_{ir}x+b_{ir}+W_{hr}h+b_{hr})$$
$$z=\sigma(W_{iz}x+b_{iz}+W_{hz}h+b_{hz})$$
$$n=\tanh(W_{in}x+b_{in}+r\odot(W_{hn}h+b_{hn}))$$
$$h'=(1-z)\odot n+z\odot h$$

With old state .2, candidate .8 and z=.75, new state=.35. Large z preserves previous information. The reset gate controls how previous state contributes to the candidate. Gates are learned, not grammar flags.

Actual decoder input concatenates previous action/pointer embedding and three attention context vectors, each d-wide. GRU input size=4d=512, hidden size=128. It is recurrent over structural actions; the separate pushdown grammar keeps exact legal tree state. Neural state is approximate semantic memory, while grammar stack is exact symbolic memory.

GRUCell has 3d(4d)+3d²+6d parameters = 246,528 for d=128. [[64 - GRU decoder state and history]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
