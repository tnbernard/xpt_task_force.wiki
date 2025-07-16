This solver allows for direct comparison between several common numerical schemes.

### Time Integration Schemes
The time integrator can be selected in `SimConfig` via the `integrator_type` variable.
*   **`euler` (Forward Euler):** A simple, first-order accurate method. It is fast but requires a very small time step to remain stable.
*   **`rk4` (Runge-Kutta 4):** A fourth-order accurate method. It is highly accurate and has a much larger stability region than Euler, allowing for significantly larger time steps and faster simulations for a given accuracy.

### Spatial Discretization Schemes
The scheme for the parallel gradient `∇_||` can be selected in `SimConfig` via the `scheme_type` variable.

#### Centered Differencing (`centered`)
*   **Method:** A second-order accurate, non-dissipative scheme.
*   **Behavior:** Excellent at preserving the shape and amplitude of smooth structures. However, it is prone to producing unphysical oscillations (overshoots and undershoots) near sharp gradients, as seen in the comparison below.
*   **Use Case:** Ideal for problems where high accuracy is paramount and the solution is known to be smooth.

#### Upwind Differencing (`upwind`)
*   **Method:** A first-order accurate, highly dissipative scheme. The implementation correctly uses a **backward difference** based on the positive advection velocity.
*   **Behavior:** Very stable and guaranteed not to produce oscillations. This stability comes at the cost of significant **numerical diffusion**, which smears out sharp features and artificially damps amplitudes.
*   **Use Case:** Useful for problems where stability is the primary concern, or as a component in more advanced schemes.

#### Blended Differencing (`blended`)
*   **Method:** A higher-order scheme that adaptively blends the `centered` and `upwind` methods. It uses a "smoothness sensor" to detect sharp gradients.
*   **Behavior:** It combines the best of both worlds. It acts like the accurate centered scheme in smooth regions and automatically adds the dissipative upwind scheme near sharp features to suppress oscillations.
*   **Use Case:** The recommended scheme for general-purpose problems, providing a good balance of accuracy and stability.

### Interpolation Schemes
* **Bilinear:**
* **Catmull-rom:**
* **Hermite:**

### Comparison of Schemes
The animation below compares the results for the Isotropic Blob problem using the three spatial schemes with an RK4 integrator.

https://github.com/user-attachments/assets/c0241748-6008-40a0-b434-00c4049f8f88

*   **Centered (Left):** Preserves amplitude but shows faint unphysical oscillations around the edges.
*   **Upwind (Center):** No oscillations, but the blob's amplitude rapidly decays due to numerical diffusion.
*   **Blended (Right):** The ideal result. The amplitude is well-preserved, and the oscillations are effectively damped.

---