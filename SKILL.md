---
name: excalidraw-style
description: Generate Excalidraw diagrams with a professional, clean, and consistent style.
user-invocable: true
---

# Excalidraw Style Skill

A Claude Code skill for generating Excalidraw diagrams with professional, clean, and consistent styling.

## Style Specification

### Color Scheme

**Role / Identity Colors**:
- User / Client: `stroke: #1971c2, background: #a5d8ff` (Blue)
- Merchant / Receiver: `stroke: #2f9e44, background: #b2f2bb` (Green)
- Operator: `stroke: #f08c00, background: #ffec99` (Orange)
- Crypto / Payment Service: `stroke: #9c36b5, background: #eebefa` (Purple)
- Smart Contract / Blockchain: `stroke: #099268, background: #96f2d7` (Teal)

**Semantic Colors**:
- Error / Warning / Private Key: `stroke: #e03131, background: #ffc9c9` (Red)
- Success / Safe: `stroke: #2f9e44, background: #d3f9d8` (Green)
- Info: `stroke: #1971c2, background: #e7f5ff` (Blue)
- Neutral text: `#1e1e1e` (Black)
- Divider: `#868e96` (Gray)

### Stroke Style

**Stroke Width**:
- Normal elements, arrows, text: `strokeWidth: 1`
- Emphasis elements, Actor borders, important containers: `strokeWidth: 2`

**Line Style**:
- Flowchart / Sequence diagram: `roughness: 0` (Professional)
- Concept / Architecture diagram: `roughness: 1` (Hand-drawn)
- Solid: `strokeStyle: "solid"`
- Dashed (lifeline only): `strokeStyle: "dashed"`

### Font Configuration

**Font Family**:
- Chinese content: `fontFamily: 8` (Noto Sans SC)
- English content: `fontFamily: 1` (Virgil)
- Code / Formula: `fontFamily: 3` (Cascadia)

**Font Size Hierarchy**:
- H1 (Main title): 36px
- H2 (Section title): 20px
- H3 (Subsection title): 16px
- Actor name / Important text: 14px
- Body / Step description: 12px (most common)
- Annotation: 10-11px
- Hint: 9px

### Shape Configuration

**Rectangle**: type: rectangle, strokeWidth: 2, roundness: { type: 3 }, fillStyle: solid

**Arrow**: type: arrow, strokeWidth: 1, startArrowhead: null, endArrowhead: arrow, strokeStyle: solid

**Text**: type: text, strokeWidth: 1, fontSize: 12, textAlign: center, verticalAlign: middle, lineHeight: 1.25

### Layout

**Sequence Diagram**:
- Actor horizontal spacing: 150px
- Actor box size: 120px (width) x 50px (height)
- Step vertical spacing: 70px
- Lifeline: vertical dashed line (strokeStyle: dashed)
- Arrow direction: left to right

**Concept Diagram**:
- Group container padding: 20px
- Element vertical spacing: 40px
- Divider margin: 30px

## Use Cases

### Sequence Diagram
- roughness: 0, horizontal Actors, dashed lifelines, arrows for message passing

### Concept Diagram
- roughness: 1, semantic colors, group containers, vertical flow arrows, comparison layout

### Architecture Diagram
- roughness: 0, role-based colors for components, rectangles for modules, arrows for data flow

## Best Practices

1. Use consistent colors for the same role/concept within a diagram
2. Use font size and stroke width to indicate importance hierarchy
3. Keep comfortable spacing between elements
4. Use short phrases, break lines when necessary
5. Align elements of the same level
6. Keep flow direction clear, avoid crossing arrows
