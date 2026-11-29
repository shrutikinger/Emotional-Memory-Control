Data_codes – Kinger, S., & Chakrabarty, M. (2026). Resting-state functional connectivity correlates of emotional memory control under cognitive load in subclinical anxiety. Neuropsychologia, 109469.
(https://doi.org/10.1016/j.neuropsychologia.2026.109469)

Overview

The figures and the statistical results reported in the manuscript  are organized into separate subfolders within the main
folder named:

    Data_codes

Each figure and the analyses associated with it has its own dedicated subfolder. These subfolders contain:

    
    A. MATLAB scripts for generating the figures
    B. Associated .mat data files
    C. Statistical analyses corresponding to the results reported in the manuscript


How to Run the Code for A, B, C

To generate the figures and reproduce the analyses:

1.  Open MATLAB

2.  Navigate to the specific figure subfolder inside code_files using
    the MATLAB command window. For example:

        cd('path_to_repository/Data_Codes/FigureX')

    Replace “FigureX” with the appropriate figure folder (e.g., Figure2,
    Figure3, Figure4).

3.  Run the main script within that folder:

        run('FigureX_script.m')

    The script will: Generate the respective figure panels; Reproduce
    the statistical analyses; Print relevant statistical outputs in the
    MATLAB Command Window


***Add the function error_ellipse to the path for generation of confidence ellipses for Figure 4,5,6,7

4- Usage and Attribution: This dataset is shared openly for reuse in research. If this data and codes contribute to your work, please cite the accompanying paper: Kinger, S., & Chakrabarty, M. (2026). Resting-state functional connectivity correlates of emotional memory control under cognitive load in subclinical anxiety. Neuropsychologia, 109469. https://doi.org/10.1016/j.neuropsychologia.2026.109469

Notes
For any questions regarding data organization or code execution, please
contact Shruti Kinger <shrutik@iiitd.ac.in>.

