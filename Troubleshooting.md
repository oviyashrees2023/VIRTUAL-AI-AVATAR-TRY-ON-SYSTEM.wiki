# Troubleshooting

# Texture Not Loading

Check:
- Correct texture path
- MTL map_Kd
- Flask serving routes

---

# OBJ Too Large

Re-export OBJ from Blender with:
- Apply Modifiers
- Selection Only

---

# GitHub Push Failed

Large files above 100MB are blocked.

Remove:
- .blend
- .blend1

Use:
- Git LFS
- Optimized OBJ

---

# Dress Not Fitting

Use:
- Shrinkwrap modifier
- Scale adjustment
- Apply transforms

---

# Flask API Not Working

Check:
- Flask running on port 5000
- CORS enabled