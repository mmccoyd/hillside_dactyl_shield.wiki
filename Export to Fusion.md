# Export PCB shape as Step file for use in Fusion

File | Export | Step 

-   It will warn about the Scaled pin header models not being accurate.
    Which is fine.
-   Settings
    -   Board Options
        -   Export board body
        -   Export components matching "*2*" for mostly just the right side.
    -   Conductor: (as is, all off)
    -   Coordinates: Grid origin
    -   Options: Substitute, Overwrite, Optimize, Outline tight
