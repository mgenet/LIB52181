# LIB52181

Course library of MEC_52181 (École polytechnique): helpers used in the exercise notebooks.

Modules:
* `LIB52181.Viewer`: interactive viewer (itkwidgets) for series of images (vti/vtk) and meshes (vtu/vtk).
* `LIB52181.generate_images`: generation of synthetic images with `dolfin_warp`.
* `LIB52181.read_VTU_file`, `LIB52181.write_VTU_file`, `LIB52181.write_XML_file`: file helpers.

It needs the course environment (FEniCS 2019.1, vtk, itkwidgets, `dolfin_warp`), cf. https://gitlab.inria.fr/mgenet/mec-581-repo-2-docker.

Install: `pip install --no-deps git+https://github.com/mgenet/LIB52181.git`
Install for development (from a clone): `pip install --no-deps -e .`
