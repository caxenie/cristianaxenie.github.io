---
layout: archive
title: "NCS Lab"
permalink: /ncslab/
author_profile: true
---

<img width="499" height="394" alt="NCS" src="https://github.com/user-attachments/assets/5b1fbdc2-2c1b-4fac-abc6-be3b988be708" />

Welcome to the _**N**uromorphic **C**omputing **S**olutions_ (**NCS**) Lab, led by [Prof. Dr. Cristian Axenie](https://www.iis.fraunhofer.de/de/ff/kom/ki/snn.html). We are a research laboratory within the [Fraunhofer Institute for Integrated Circuits IIS](https://www.th-nuernberg.de/en/) in Erlangen, Germany. We are sponsored by a prestigious [ATTRACT Research Grant](https://www.fraunhofer.de/en/jobs-and-career/professionals/fraunhofer-attract-funding-program.html).

<img width="2048" height="1536" alt="IMG_5730" src="https://github.com/user-attachments/assets/ba841b95-958f-4bef-aca2-997e127a59cf" />

{% include base_path %}

Research agenda
======
Traditional processors, such as computer processors (CPUs), graphics processing units (GPUs), and microcontrollers (MCUs), have formed the foundation of digital data processing for decades. These systems are predominantly based on von Neumann architectures or variations thereof. However, with the emergence of deep neural networks (DNNs), these traditional systems are reaching their limits in terms of energy consumption and processing speed. Neuromorphic processors (NPUs) are considered the solution to these challenges, as their biologically inspired architecture differs fundamentally from established processor types.


<img width="770" height="299" alt="image" src="https://github.com/user-attachments/assets/8654c474-67c0-4407-a412-4da6ad49aca8" />


The parallel processing structure and the co-location of the processing unit and memory enable extremely efficient execution of AI tasks on these NPUs. In addition, the biologically inspired architecture enables the implementation of novel AI approaches, such as spiking neural networks (SNNs). SNNs are a special class of neural networks that mimic the functioning of the human brain even more closely than the widely used DNNs. Key differences include event-driven data processing via spikes and the ability to capture temporal information. This gives SNNs the potential to be more powerful and efficient in various applications, which explains the increased research interest in recent years.

When implementing SNNs and NPUs in practice, industrial companies face significant obstacles:

- Difficult execution and training
- Fragmented software and hardware market and lack of acceptance
- Lack of unified methodology

The Neuromorphic Computing Solutions Group systematically addresses these challenges in the development and implementation of neuromorphic AI solutions and their industrial adoption.


<img width="1019" height="692" alt="761385022-681c9810-2859-4af7-9eb6-89d3d4a5102a" src="https://github.com/user-attachments/assets/335d855b-a596-4b54-b124-b8118e41427a" />


Research themes
======

**Development of a neuromorphic closed-loop AI toolset**
<details>
	<p> The novel toolset encompasses efficient training, optimisation, and flexible porting of neuromorphic neural networks to improve integration into existing architectures and promote the interoperability of software and hardware. It forms the basis for the implementation of reference designs and benchmarking and takes into account aspects of data fusion and heterogeneous architectures combining conventional and spiking neural networks.</p>
</details>

**Benchmark-based system design**
<details>
		<p> The system design follows a benchmarking-based approach. In this process, benchmarking is performed at the system level using concrete, industry-relevant use cases. Automatically generated reports serve as the basis for customer interaction, for example, to quickly select target hardware.</p>
</details>

**Development of demonstrators**
<details>
<p>Based on the implemented reference designs, application-specific demonstrators are developed. The demonstrators facilitate industry interaction and build confidence in the technology. </p> 
<img src="https://github.com/caxenie/cristianaxenie.github.io/raw/master/files/CristianAxenie_SPICES_Lab_Research_theme_antifragile_ctrl.png" width="80%" height="80%">
</details>




Publications
======
  <ul>{% for post in site.publications %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
  
