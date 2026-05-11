# Blender Workflow

# Tools Used

- Blender
- MakeHuman

---

# Avatar Creation

1. Create avatar in MakeHuman
2. Export OBJ + MTL
3. Import into Blender

---

# Dress Fitting

1. Import dress model
2. Scale dress
3. Apply Shrinkwrap modifier
4. Adjust offset
5. Fit to avatar

---

# Removing Body

1. Separate clothing mesh
2. Delete body mesh
3. Keep dress only

---

# Export Settings

```text
File → Export → Wavefront (.obj)
```

Enable:
- Selection Only
- Apply Modifiers
- Write Materials

Disable:
- Vertex Colors
- Polygroups