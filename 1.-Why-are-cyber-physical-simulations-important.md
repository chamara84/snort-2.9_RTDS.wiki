# Why are cyber-physical simulations important
In the modern power-grid, significant number of devices are controlled by intelligent electronic devices. Moreover, these intelligent devices will depend on cyber-physical systems (CPS) to self-monitor; optimize; and even autonomously balance demand and supply of energy. In the future, these systems will rely less on human control and more on the intelligence embedded in the artificial intelligence (AI)-enabled core processors.
The intelligence-enabled devices require tight coordination and integration between the virtual cyber-world and the physical world. To meet these complexity and integration requirements, designers of cyber-physical intelligent systems need to use advanced simulation platforms like the RTDS that is capable of simulating power systems in very high detail that validate product and system design in the physical world.
However, in the recent years, like all other connected systems the communication networks in power systems started to feel the effects of cyber attacks. For example in 2019, hackers used firewall vulnerabilities to cause periodic "blind spots" for grid operators in the western US with "denial-of-service" attack for about 10 hours. However, it did not affect the delivery of power. In 2015, a more devastating cyber attack took place targeting three energy distribution companies in the Ukraine that resulted in power disruption to the end customers. As a result, the research community needed tools to analyse the effect of cyber attacks on the power systems. This need required simulation platforms that can simulate both the power system and the resultant network effects of the cyber-attacks on the communication protocols.
Being world standard in Real time power system simulation, we decided to create a tool that enables our customers to carry out modifications to the information content of the packets and network congestion conditions such as delay, jitter, packet loss and corruption. Having the power system modelled in sufficient detail in the RTDS and interfacing the models to control systems using the GTNET cards, the researchers can use this tool to exert packet content and timing modifications to analyse the their effect on the power system. Since the power system is a model, the researcher can rerun the scenario multiple times to have a better understanding. Therefore, the user can have the benefits outlined below:
•	Can Test the robustness of the control system to malicious data using Real Time Simulations
•	Fine tune the control system algorithms to perform better correlation analysis in determining the correctness of data before making decisions
•	Conduct anomaly detection training in the anomaly detection engines and test the engine performance 

## 1.1.	Why use the RTDS Simulator for Cybersecurity co-simulation
When doing power system simulations the simulation model should be able to represent the actual power system. Therefore, it should be able to give the same output an actual power system component should give for a given input. The RTDS Simulator is capable of Simulating a Power system in very high detail in real time. Furthermore, we have validated and fine tuned the accuracy of our models based on experience with customers around the globe. Our simulator is capable of running both Power system and control system Hardware in the loop simulations with high accuracy while being user friendly. In addition to the digital and analog input and outputs our simulator has network interfaces which supports a variety of ICS protocols like DNP3, MODBUS, IEC104, PMU, GOOSE, SV and MMS. Having all these tools at their disposal, the users can do what if analysis without the risk of damage to the power system equipment while having the advantage of reproducibility. In the figure below, we show the different layers in a power system. The RTDS simulator is in the first layer which models the power system. In the next layer we have the measurement protection and control layer. The interface of this layer to the RTDS can be through Ethernet communication, Analog I/O or Digital I/O. When the communication is via Ethernet communication the hackers can modify the GOOSE, SV and PMU data that is communicated to the Measurement, Protection, Automation and control layer.  The data in this layer is communicated to the Applications layer through the communications layer.  


<p align="center">
    <img src="images/layersOfPowerSysModel.png"> <br>
<b>Figure 1:</b>  Layers of a Power system model
</p>

The data transmitted can be modified, corrupted, dropped, reordered or delayed. The tool that we are introducing is capable of all of these functions. 
## 1.2.	The inline packet modifier
The inline packet modifier that we developed takes advantage of two open source tools. The first is the Snort IPS and the other is the Linux traffic control. We have modified the already available dynamic preprocessors DNP3 and Modbus in Snort to carryout packet modification. Furthermore, we added dynamic preprocessors for the protocols PMU, IEC104 and MMS. We also added preprocessors to process and modify the GOOSE and SV frames. Then to simulate the traffic conditions, we make use of the Linux traffic control together with the “netem” queuing discipline. In the rest of this report we explain how these tools are used in our tool and how to control them using our GUI.  










