# Export PCB shape as Step file for use in Fusion

File | Export | Step 

-   It will warn about the Scaled pin header models not being accurate.
    Which is fine.
-   Settings
    -   Board 
        -   body
        -   components matching "*2*" for mostly just the right side.
    -   Conductor: all off, as is
    -   Coordinates: Grid origin
    -   Options: Substitute, Overwrite, Optimize, Outline tight
