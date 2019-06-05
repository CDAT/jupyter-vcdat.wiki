# Frequently Asked Questions (FAQ)

### Q1. How do I change the colormap?
In a cell type 
```python
vcs.listelements("colormap")
```
this shows the available colormaps, like "rainbow"

To change the colormap on your active canvas
```python
canvas.setcolormap("rainbow")
```

Then click on the "plot" button again to replot