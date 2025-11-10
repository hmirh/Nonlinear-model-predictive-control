# Discrete-Time MPC for a 2-State System using do-mpc

This repository contains a Python Jupyter Notebook implementing a **discrete-time Model Predictive Controller (MPC)** for a linear two-state system using the [`do-mpc`](https://www.do-mpc.com/en/latest/) library.  
The project demonstrates how to define, configure, and simulate an MPC controller with CasADi symbolic modeling and visualize its closed-loop performance.

---

## 🚀 Features

- Implements a **discrete-time** linear model:
  \[
  x_{k+1} = A x_k + B u_k
  \]
  where  
  \(A = \begin{bmatrix} 1 & 1 \\ 0 & -0.9984 \end{bmatrix}\),  
  \(B = \begin{bmatrix} 0 \\ 0.2343 \times 10^{-3} \end{bmatrix}\).

- Defines a **quadratic cost function**:
  \[
  J = (x_1 - 5)^2 + x_2^2
  \]

- Uses `do-mpc` to:
  - Build the symbolic model (`casadi` backend)
  - Configure MPC controller (horizon, sampling time, constraints)
  - Run closed-loop simulation and visualize results

- Includes plots for:
  - State trajectories \(x_1, x_2\)
  - Control signal \(u\)
  - MPC predictions and simulation history

---

## 🧰 Dependencies

Install dependencies using pip:
```bash
pip install numpy matplotlib do-mpc casadi
