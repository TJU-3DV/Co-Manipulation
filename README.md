# Scalable Multi-Human Cooperative Manipulation via Commander–Executor Coordination


<p align="center">
  <a href="https://www.buzhenhuang.com/">Buzhen Huang</a> &nbsp;&middot;&nbsp;
  <a href="https://www.buzhenhuang.com/team/">Xingchen Wu</a> &nbsp;&middot;&nbsp;
  <a href="https://yywqwq.github.io/">Yuanwang Yang</a> &nbsp;&middot;&nbsp;
  <a href="https://www.buzhenhuang.com/team/">Chenyi Xie</a> &nbsp;&middot;&nbsp;
  <a href="https://cic.tju.edu.cn/faculty/likun/">Kun Li</a>
</p>

<p align="center"><em>Tianjin University</em></p>

<p align="center">
  <a href="https://www.buzhenhuang.com/works/Co-Manipulation.html">🌐 Project Page</a> &nbsp;&middot;&nbsp;
  <a href="https://arxiv.org/abs/2610.14911">📄 arXiv</a>
</p>




<div style="text-align: center;">
    <img src="assets/teaser.png" alt="Teaser" width=100% >
</div>

Official Implementation of the paper "Scalable Multi-Human Cooperative Manipulation via Commander–Executor Coordination".

## Installation

Download Isaac Gym from [website](https://developer.nvidia.com/isaac-gym), or using CLI commands:

```bash
wget https://developer.nvidia.com/isaac-gym-preview-4
tar -xvzf isaac-gym-preview-4
```

Create python virtual environment

```bash
conda create -n CoManipulation python=3.8
conda activate CoManipulation
```

Install IsaacGym wrappers for Python:

```bash
pip install -e isaacgym/python
```

Install other dependencies:

```bash
pip install -r requirements.txt
```


## Code Release

The code will be made publicly available upon acceptance of the paper.

### Single Agent Carrying


<table>
  <tr>
    <td align="center" width="50%">
      <strong>Potted Plant</strong><br>
      <a href="assets/demos/single-person-plant.mp4"><img src="assets/demos/single-person-plant.gif" alt="One participant carries a potted plant through a left turn" width="420"></a>
    </td>
    <td align="center" width="50%">
      <strong>Dining Chair</strong><br>
      <a href="assets/demos/single-person-chair.mp4"><img src="assets/demos/single-person-chair.gif" alt="One participant carries a dining chair through a right turn" width="420"></a>
    </td>
  </tr>
</table>

### Dual Agent Carrying

<table>
  <tr>
    <td align="center" width="50%">
      <strong>Desk</strong><br>
      <a href="assets/demos/two-person-desk.mp4"><img src="assets/demos/two-person-desk.gif" alt="Two participants carry and turn a desk" width="420"></a>
    </td>
    <td align="center" width="50%">
      <strong>Bench</strong><br>
      <a href="assets/demos/two-person-bench.mp4"><img src="assets/demos/two-person-bench.gif" alt="Two participants carry and turn a bench" width="420"></a>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" width="50%">
      <strong>Three Participants</strong><br>
      <a href="assets/demos/three-person-cooperation.mp4"><img src="assets/demos/three-person-cooperation.gif" alt="Three participants cooperatively transport an object" width="420"></a>
    </td>
    <td align="center" width="50%">
      <strong>Five Participants</strong><br>
      <a href="assets/demos/five-person-cooperation.mp4"><img src="assets/demos/five-person-cooperation.gif" alt="Five participants cooperatively transport a shared table" width="420"></a>
    </td>
  </tr>
</table>

### High Level Planning


<table>
  <tr>
    <td align="center" width="50%">
      <strong>Living-Room Rearrangement</strong><br>
      <a href="assets/llm_planner.gif"><img src="assets/llm_planner.gif" alt="Sequential furniture rearrangement in a living room" width="420"></a>
    </td>
    <td align="center" width="50%">
      <strong>Five-Object Transport</strong><br>
      <a href="assets/demos/five-object-transport.mp4"><img src="assets/demos/five-object-transport.gif" alt="Scene demonstration of transporting five objects from outdoors into an apartment" width="420"></a>
    </td>
  </tr>
</table>


## Acknowledgment
This work builds upon ideas and open-source implementations from the following projects: 
- [CooHOI](https://github.com/Winston-Gu/CooHOI)  
- [Event-Driven-Storytelling](https://github.com/rms0329/Event-Driven-Storytelling)



## Citation

If you find this work useful, please cite [our paper](https://arxiv.org/abs/2610.14911):

```bibtex
@misc{huang2026scalablemultihumancooperativemanipulation,
  title={Scalable Multi-Human Cooperative Manipulation via Commander-Executor Coordination},
  author={Buzhen Huang and Xingchen Wu and Yuanwang Yang and Chenyi Xie and Kun Li},
  year={2026},
  eprint={2610.14911},
  archivePrefix={arXiv},
  primaryClass={cs.RO},
  url={https://arxiv.org/abs/2610.14911},
}
```
