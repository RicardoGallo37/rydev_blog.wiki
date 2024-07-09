# Using Dsim Simulator to Verify RTL Designs

This demo focuses on leveraging the Dsim simulator to validate RTL designs, featuring generic components such as UART, adders, and decoders.
 It demonstrates the process of simulating and testing these designs using Dsim, highlighting its basic capabilities in ensuring thorough validation and performance evaluation.

## __Prerequisites__

- Clone the repository:
```sh
git clone https://github.com/username/rydev-blog.git
```
- [Install Dsim Desktop](https://help.metrics.ca/support/solutions/articles/154000141162-install-dsim-desktop)
- [Licensing](https://help.metrics.ca/support/solutions/articles/154000146984)
  
## __Running the Dsim Demo Project__

In the repository, we have prepared a project that will be used for demonstration, so make sure to start with these steps.

1. Open Visual Studio Code.
2. Open the cloned repository folder `rydev-blog` in VS Code.
3. Ensure Dsim extension is installed and enabled.

Let's now proceed to learn how to run an existing Dsim project.

### __Open the Dsim Project__

In VS Code, click on the Dsim-Desktop extension, then click on "Open a Project" as seen in the image below.

<p align="left">
<img src = https://github.com/RicardoGallo37/rydev_blog/blob/master/doc/wiki_img/open_dsim_pry.PNG?raw=true)
</p>

Select the desired project, in this case **modules_verif.dpf**.

<p align="left">
<img src = https://github.com/RicardoGallo37/rydev_blog/blob/master/doc/wiki_img/select_modules_verif_pry.PNG?raw=true"/>
</p>

### __Compile the Source Files__

With the project open, locate all the RTL blocks to simulate in the Library configuration. To compile all, click on "Compile Project."

<p align="left">
<img src = https://github.com/RicardoGallo37/rydev_blog/blob/master/doc/wiki_img/compile_dut_libs.PNG?raw=true"/>
</p>

### __Simulate__

With the files compiled, go to the simulation configuration section. Run a testbench for each DUT by clicking "Run" on the desired simulation.

<p align="left">
<img src = https://github.com/RicardoGallo37/rydev_blog/blob/master/doc/wiki_img/run_sim.PNG?raw=true"/>
</p>

## __Results__

Explore the generated output, logfiles, and waveform visualizations to analyze simulation results effectively.

### __Output Terminal__

- When the simulation is executed, the output terminal displays the tasks of the simulator and the testbench. It also shows any errors or warnings that need to be corrected.

### __Logfiles__

- The information displayed in the output terminal is stored in a `dsim.log` file in the project directory, in this case in **/verif/dsim.log**.

### __Wave Viewer__

- The simulations are configured to generate a value change dump file that contains the testbench signals over time.

    To visualize these timing diagrams, select the .mxd file you want to view, then select the signals of the simulated DUT.

    <p align="left">
    <img src= "https://github.com/RicardoGallo37/rydev_blog/blob/master/doc/wiki_img/open_waves.PNG?raw=true"/>
    </p>

    Finally, insert the signals and use the tools to navigate the diagram.

    <p align="left">
    <img src= "https://github.com/RicardoGallo37/rydev_blog/blob/master/doc/wiki_img/view_signals.PNG?raw=true"/>
    </p>

## __Conclusions__

The demo illustrates how Dsim facilitates efficient RTL design verification from within Visual Studio Code, emphasizing its role in improving development processes by providing robust testing and simulation environments.

## Tips

- **Compile Designs After Making Changes:** remember to compile your designs after fixing errors or making modifications before running simulations again. This ensures that the latest changes are accurately reflected in your simulations.
