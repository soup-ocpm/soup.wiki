# 📚 User Guide

## Upload and Preview CSV
1. Navigate to **Upload CSV**
2. Upload `.csv` file
3. Preview data in table format
4. Use sidebar to define:
   - **Entity**: attributes for entity nodes
   - **Property**: attributes for event node properties

## Graph Generation
- Graph auto-generated after selection
- Summary includes number of nodes and query execution time

## EKG Summary & Operations
From sidebar:
- Visualize Graph
- Analyze Graph
- Download JSON
- Delete Graph
- Group Nodes (Class Graph)

## Node Aggregation
After defining aggregation properties:
- Class nodes are created
- Features:
  - Search
  - Customize Graph View
  - Export as `.svg`
  - Delete Graph

# Soup at Work

<table>
    <tr>
        <td> <img src="./img/upload.png" alt="Upload Data" width="2400" /> </td>
       <td>
        <strong>Upload Data</strong><br>
        SOUP allows users to upload event logs in CSV format for the automatic creation of EKGs.
        Simply navigate to the <em>"Upload CSV"</em> section and follow the step-by-step instructions to correctly import your log file.
        Once uploaded, the file is parsed and a preview table displays the detected entities and properties.
        A dynamic sidebar panel lets users select which entities and attributes to include in the analysis,
        simplifying the EKG generation process by filtering out irrelevant data.
        </td>
    </tr>
    <tr>
        <td> <img src="./img/card-data.png" alt="Show Data" width="2400" /> </td>
        <td>
        <strong>Show Data</strong><br>
        After uploading the CSV file and selecting relevant entities, SOUP automatically generates the EKG and stores it in Memgraph.
        The tool provides immediate feedback by displaying key statistics, as the number of nodes and relationships created,
        and the total construction time. These insights give users a quick overview of the graph’s size and structural complexity.
        </td>
    </tr>
    <tr>
        <td> <img src="./img/card-data.png" alt="View Graph" width="400" /> </td>
        <td> <strong>View and Manipulate Graph</strong><br> 
        The sidebar enables users to interactively explore the generated EKG through intuitive navigation tools. 
        Available operations include zooming, panning, expanding nodes, and traversing edges. Users can search for specific nodes or relationships,
        customize the graph’s appearance, and export it in SVG or JSON formats. </td>
    </tr>
    <tr>
        <td> <img src="./img/agg-ekg.png" alt="Aggregate Graph" width="400" /> </td>
        <td> <strong>Aggregate Graph</strong><br> 
        SOUP enables users to aggregate nodes into higher-level <em>Classes</em>, simplifying the visualization of complex event structures.
        By selecting attributes for aggregation, users can generate a <strong>Class Graph</strong>, where related entities are grouped accordingly.
        </td>
    </tr>
    <tr>
        <td> <img src="./img/filter.png" alt="Filter Graph" width="400" /> </td>
        <td> <strong>Filter Graph</strong><br> 
        To enhance analysis capabilities, SOUP offers a variety of filtering options inspired by traditional process mining techniques.
        Users can refine the EKG by applying filters based on:
            <ul>
                <li><strong>Timestamp ranges</strong> – isolate events within specific time windows</li>
                <li><strong>Activity frequency</strong> – filter by how often specific activities occur</li>
                <li><strong>Performance duration</strong> – include or exclude traces based on execution time</li>
                <li><strong>Variant occurrence</strong> – focus on traces with specific behavioral patterns</li>
                <li><strong>Inclusion/Exclusion of activities</strong> – show or hide selected activities</li>
            </ul>
            All filter configurations are saved as part of the EKG analysis history and can be exported, archived, or reloaded for reuse in future sessions. If a filter invalidates or conflicts with another, SOUP will notify the user to maintain analysis consistency.
        </td>
    </tr>
</table>
