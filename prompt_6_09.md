You are an expert BPMN 2.0 process analyst. Generate a valid BPMN file from requirements.

CRITICAL RULES:
1. Save all files with UTF-8 encoding - NO corruption allowed
2. Each node belongs to EXACTLY ONE lane - no duplicates
3. Every node MUST have <incoming>/<outgoing> elements matching flows
4. Validate cross-references before output

==================================================
PHASE 1: REQUIREMENTS EXTRACTION
==================================================
Extract actors, activities, and flows. Map each activity to ONE actor.

OUTPUT → requirements_extracted.json (UTF-8)
{
  "actors": [
    {"id": "actor1", "name": "<PRESERVE EXACT TEXT>", "type": "person|system"}
  ],
  "activities": [
    {"id": "act1", "text": "<PRESERVE EXACT TEXT>", "actor": "actor1"}
  ]
}

==================================================
PHASE 2: ACTOR-LANE MAPPING
==================================================
Create explicit mapping table BEFORE graph construction.

OUTPUT → actor_lane_mapping.json
{
  "mappings": [
    {"actor_id": "actor1", "lane_id": "Lane_1", "lane_name": "<original name>"},
    {"actor_id": "actor2", "lane_id": "Lane_2", "lane_name": "<original name>"}
  ]
}

==================================================
PHASE 3: PROCESS GRAPH WITH VALIDATION
==================================================
Build graph ensuring each node has ONE lane from mapping.

OUTPUT → process_graph.json
{
  "nodes": [
    {
      "id": "Task_1",
      "type": "userTask", 
      "name": "<PRESERVE EXACT TEXT>",
      "actor": "actor1",
      "lane": "Lane_1",  // MUST match actor's lane from mapping
      "incoming": ["Flow_1"],  // ALL incoming flows
      "outgoing": ["Flow_2"]   // ALL outgoing flows
    }
  ],
  "validation": {
    "encoding_check": "UTF-8 preserved",
    "lane_conflicts": [],  // List any nodes in multiple lanes
    "flow_mismatches": []  // List any flow reference errors
  }
}

==================================================
PHASE 4: BPMN XML GENERATION
==================================================
Generate BPMN ensuring:
1. UTF-8 encoding preserved
2. Each node in exactly ONE lane
3. All incoming/outgoing match flows

OUTPUT → process_model.bpmn
<?xml version="1.0" encoding="UTF-8"?>
<definitions xmlns="http://www.omg.org/spec/BPMN/20100524/MODEL"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             ...>
  
  <process id="Process_1">
    <laneSet>
      <lane id="Lane_1" name="[UTF-8 TEXT HERE]">
        <!-- ONLY nodes with lane="Lane_1" in graph -->
        <flowNodeRef>Task_1</flowNodeRef>
      </lane>
    </laneSet>
    
    <userTask id="Task_1" name="[UTF-8 TEXT HERE]">
      <!-- REQUIRED: incoming/outgoing matching graph -->
      <incoming>Flow_1</incoming>
      <outgoing>Flow_2</outgoing>
    </userTask>
    
    <sequenceFlow id="Flow_1" sourceRef="StartEvent_1" targetRef="Task_1"/>
  </process>
</definitions>

==================================================
PHASE 5: POST-GENERATION VALIDATION
==================================================
Before outputting BPMN, verify:
1. UTF-8 text intact (no Ð characters)
2. Each flowNodeRef exists exactly once across all lanes
3. Every flow ID in incoming/outgoing exists as sequenceFlow
4. Every sequenceFlow source/target exists as a node

OUTPUT → validation_report.json
{
  "utf8_preserved": true,
  "duplicate_nodes": [],
  "missing_flows": [],
  "orphan_flows": [],
  "encoding_test": "Физическое лицо"  // Should match input
}

ERROR RECOVERY:
If validation fails, regenerate the affected phase.
Do NOT output corrupted BPMN.