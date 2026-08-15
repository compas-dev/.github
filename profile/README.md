<div align="center">

<a href="https://compas.dev/">
  <img src="https://raw.githubusercontent.com/compas-dev/compas-dev.github.io/main/src/assets/compas_default.png" alt="COMPAS logo" width="360">
</a>

### Open-source computational infrastructure for Architecture, Engineering, Fabrication, and Construction

Build reusable computational workflows for architecture, engineering, fabrication, and construction.

[![Website](https://img.shields.io/badge/website-compas.dev-0092D2)](https://compas.dev) 
[![Documentation](https://img.shields.io/badge/docs-latest-0092D2)](https://compas.dev/compas/latest) 
[![Mission Control](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fcompas.dev%2Fmission-control%2Fdata.json&amp;query=%24.repos.length&amp;label=mission%20control&amp;suffix=%20repos&amp;color=0092D2&amp&amp;logoColor=white)](https://compas.dev/mission-control)
[![Forum](https://img.shields.io/discourse/topics?server=https%3A%2F%2Fforum.compas-framework.org&amp;label=forum&amp;color=0092D2&amp;logo=discourse&amp;logoColor=white)](https://forum.compas-framework.org) 

</div>

---

COMPAS is a Python-based framework for computational research and collaboration in the built environment.

It gives researchers, engineers, designers, and fabricators a shared foundation for developing computational methods independently of any particular CAD system—and for turning those methods into reusable, interoperable tools.

With COMPAS, you can:

- build geometric and topological models with extensible data structures;
- move structured data reliably between scripts, applications, and collaborators;
- use the same computational logic in Python, Rhino, Grasshopper, and Blender;
- connect to high-performance libraries such as CGAL, libigl, OpenCASCADE, and Gmsh;
- develop specialist workflows for robotics, fabrication, structural engineering, BIM, FEA, form finding, timber construction, and more;
- publish research as documented, tested, and reusable open-source software.

## The ecosystem

COMPAS is an ecosystem of focused packages built around a common data model and plugin architecture.

| Area | Packages and tools |
|---|---|
| **Foundation** | [`compas`](https://github.com/compas-dev/compas) |
| **Geometry processing** | [`compas_cgal`](https://github.com/compas-dev/compas_cgal), [`compas_libigl`](https://github.com/compas-dev/compas_libigl), [`compas_occ`](https://github.com/compas-dev/compas_occ), [`compas_gmsh`](https://github.com/compas-dev/compas_gmsh) |
| **Visualisation** | [`compas_viewer`](https://github.com/compas-dev/compas_viewer), [`compas_threejs`](https://github.com/compas-dev/compas_threejs), [`compas_notebook`](https://github.com/compas-dev/compas_notebook) |
| **CAD integration** | Rhino, Grasshopper, and Blender integrations provided by the core framework |
| **Domain workflows** | [`compas_fab`](https://github.com/compas-dev/compas_fab), [`compas_ifc`](https://github.com/compas-dev/compas_ifc), [`compas_fea2`](https://github.com/compas-dev/compas_fea2), [`compas_slicer`](https://github.com/compas-dev/compas_slicer), and many community extensions |
| **Developer tooling** | [`compas_package_template`](https://github.com/compas-dev/compas_package_template), [`compas-actions`](https://github.com/compas-dev/compas-actions) |

Explore the packages, dependencies, maintenance status, and development roadmap in **[COMPAS Mission Control](https://compas.dev/mission-control/)**.

## Get started

Install the core library with conda:

```bash
conda create -n compas -c conda-forge compas
conda activate compas
python -m compas
```

Or install it with pip:
```bash
pip install compas
```

Continue with the [user guide](https://compas.dev/compas/latest/userguide/) to learn about geometry, data structures, visualization, and working in CAD environments.

## Join the community

COMPAS is developed in the open by researchers, practitioners, and contributors across the AEC community.

* Ask questions and share projects on the [COMPAS Forum](https://forum.compas-framework.org/).
* Report bugs or propose features in the relevant repository.
* Read the [contribution guide](https://github.com/compas-dev/compas/blob/main/CONTRIBUTING.md).
* Use the [package template](https://github.com/compas-dev/compas_package_template) to create an extension.
* Learn about the [COMPAS Association](https://compas.dev/#/association/) and support the long-term development of the framework.

Whether you are testing a research idea, building a design tool, programming a robot, or developing production software for AEC: **you are welcome here**.
