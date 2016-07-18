# Example reconstructions
The quad-rotor flies in the room capturing images.

[[https://github.com/asadat/sparse_reconstruction/blob/master/examples/lab.png|alt=example_room]]  

The images are fed into PTAM to generate a 3D point cloud of the environment in real-time.

[[https://github.com/asadat/sparse_reconstruction/blob/master/examples/srecons1.png|alt=ptam_pointcloud]]  

Using the sparse_reconstruction package, a consistent 3D mesh is generated and textured.

[[https://github.com/asadat/sparse_reconstruction/blob/master/examples/lab-recons.png|alt=reconstruction]]  

(currently the texture mapping is not included in the package)