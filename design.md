1. Core Purpose

The application must provide a mechanism for a user to input raw text copied from a Path of Exile Large Cluster Jewel item and instantly receive a valid prediction of where its specific "Notable" passive skills will be positioned on the in-game skill tree (Front-Left, Back, Front-Right).

Only 3-notable Large Cluster Jewels are supported.

2. User Inputs & Interactions

    Text Input: The system must accept multiline string input (pasted text) from the user.

    Real-time Processing: The system must process the input text automatically and update the output state without requiring the user to manually click a "Submit" or "Calculate" button.

    State Reset: The system must provide a function for the user to clear the current input and reset the output display to its default/empty state.

3. System Processing & Logic

3.1 Data Loading

    On application start, the system must load cluster jewel data from cluster_jewels.json. This file is the authoritative source for all base names and notable lists. No data should be hardcoded.

3.2 Text Parsing

Upon receiving input text, the system must perform the following extractions:

    Base Grant Extraction: Scan the text for lines containing "Added Small Passive Skills grant:" to identify the jewel's base type. Strip "(enchant)" tags and trailing whitespace.

    Notable Extraction: Scan the text for lines containing "1 Added Passive Skill is" to extract notable skill names. Strip "(enchant)" tags, trailing whitespace, and formatting elements.

3.3 Base Identification

    Pattern Matching: Compare the extracted base grant line(s) against the keys in cluster_jewels.json. A base matches when all extracted grant lines are found as substrings within the base name.

    Verification: The system must identify the correct cluster jewel base by finding the single category in the database whose notables list contains all of the extracted notables.

3.4 Slot Calculation Rules

Once the notables and base are identified, the system must calculate their relative physical positions based on their fixed internal sequence within the matched base:

    Sorting: The extracted notables must be ordered according to their index (sequence position) in the system's database for that specific base.

    3-Notable Layout Rules:

        The notable with the lowest index is assigned to the Front-Left slot.

        The notable with the middle index is assigned to the Back slot.

        The notable with the highest index is assigned to the Front-Right slot.

4. System Outputs

    Extracted Data Display: The system must display the name of the detected jewel base and the total count of successfully parsed notables.

    Positional Output: The system must display the calculated layout, explicitly labeling which specific notable occupies the Front-Left, Back, and Front-Right positions.

    Error States:

        No Input / Empty: Display a standby/waiting message.

        Not Exactly 3 Notables: Display a message asking the user to paste a valid 3-notable Large Cluster Jewel.

        Unrecognized Base: If 3 notables are found but no matching base exists in the database, display an error indicating the notables could not be matched to any known cluster jewel base.

5. Resources

    cluster_examples.md has examples of what the user might paste.
    cluster_jewels.json has all the notables per category in correct order. It is the authoritative data source.
