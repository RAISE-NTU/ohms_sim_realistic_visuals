# World Query System - Quick Start Guide

## What Was Created

A complete Gazebo system plugin that queries a world for occupancy and semantic labels based on 3D points from a CSV file.

## Files Created

### Core Plugin Files
1. **Header**: `include/world_query_system/WorldQuerySystem.hh`
   - Defines the plugin class and data structures
   - Declares all public and private methods
   
2. **Implementation**: `src/WorldQuerySystem.cc`
   - Implements the plugin logic
   - Handles CSV loading, ray casting, and result output

### Configuration Files
3. **Example CSV**: `config/query_points_example.csv`
   - Sample input file with query point coordinates
   
4. **Test World**: `worlds/world_query_test.sdf`
   - Simple world for testing the plugin
   - Includes boxes and cylinders with semantic labels

### Documentation
5. **User Guide**: `docs/WorldQuerySystem.md`
   - Comprehensive documentation
   - Usage examples and API reference

6. **Launch File**: `launch/world_query_test.launch.py`
   - Easy way to test the plugin

## How It Works

1. **Initialization**: Plugin loads query points from CSV file
2. **Scene Access**: Waits for Gazebo rendering scene to be ready
3. **Ray Casting**: Performs downward ray casts from each query point
4. **Label Extraction**: Extracts semantic labels from hit objects
5. **Output**: Saves results (occupancy, labels, distances) to CSV

## Quick Test

```bash
# Source your workspace
source ~/Fusion_Experiment/ohms_sim_ws/install/setup.bash

# Launch test world
gz sim ~/Fusion_Experiment/ohms_sim_ws/src/ohms_sim/worlds/world_query_test.sdf

# Check results (after simulation runs for a few seconds)
cat world_query_results.csv
```

## Example Output Format

```csv
x,y,z,occupied,semantic_label,distance,entity_name
0.0,0.0,1.0,1,1,1.0,"ground_plane::link::visual"
5.0,5.0,1.0,1,3,0.5,"box_obstacle::link::visual"
10.0,10.0,1.0,1,2,0.0,"cylinder_obstacle::link::visual"
```

## Integration with Existing World

To use with your `flatforestv2.sdf` world:

```xml
<!-- Add this inside <world> tag -->
<plugin name="world_query_system::WorldQuerySystem" filename="WorldQuerySystem">
  <csv_file>/path/to/your/points.csv</csv_file>
  <output_csv_file>forest_query_results.csv</output_csv_file>
  <max_range>100.0</max_range>
</plugin>
```

## Customization Options

### Change Ray Direction
Edit `WorldQuerySystem.cc`, line ~298:
```cpp
gz::math::Vector3d direction(0, 0, -1);  // Current: downward
// Change to: (1, 0, 0) for horizontal, etc.
```

### Custom Semantic Labels
Edit `GetSemanticLabel()` method to add custom label extraction logic.

### Query Timing
Change iteration check in `PostUpdate()`:
```cpp
if (_info.iterations == 100)  // Current: after 100 iterations
// Change to: 50, 200, etc.
```

## Troubleshooting

**No output file generated:**
- Ensure simulation runs for at least 100 iterations
- Check console for error messages
- Verify CSV file path is correct

**Wrong semantic labels:**
- Add label plugins to your world objects
- Customize `GetSemanticLabel()` method

**Performance issues:**
- Reduce number of query points
- Increase max_range to limit ray distance
- Query once and stop simulation

## Next Steps

1. ✅ Plugin built successfully
2. Test with simple world
3. Create your own query points CSV
4. Integrate with your forest world
5. Customize for your specific needs

## Support

For detailed information, see:
- Full documentation: `docs/WorldQuerySystem.md`
- Header file: `include/world_query_system/WorldQuerySystem.hh`
- Example world: `worlds/world_query_test.sdf`
