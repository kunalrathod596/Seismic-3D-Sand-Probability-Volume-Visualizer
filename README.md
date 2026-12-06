# Seismic-3D-Sand-Probability-Volume-Visualizer
Load and visualise SEG-Y probability volumes in 3D with segyio and PyVista.
Jupyter workflow for loading a SEG-Y lithology probability volume (Emerge PNN output) and rendering it in 3D with PyVista.
It diagnoses and repairs a truncated SEG-Y export (trailing partial trace header, fixed-length flag), and QCs trace headers, coordinate scalars and IL/XL geometry.
The target TWT window is read into a decimated IL × XL × TWT cube, and sand bodies are displayed as iso-probability surfaces or voxels with vertical exaggeration.
