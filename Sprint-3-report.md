# Personal reports

![Screenshot_2023-10-14_at_22 50 50](https://github.com/alpari01/iti0303-satelliidi-projekt/assets/92253748/b8e36290-ff0a-4adf-bc85-471e78c9536c)

**Alan Parik:**
- .

Time spent: ~h


**Paula Pakina:**
- .

Time spent: ~h


**Ilja Lastovko:**
- Installed GDAL.
- Wrote an algorithm that constructs squares in matrices (if this size square cannot be built, then two times smaller square is built).
- Tested the algorithm on more complex matrices, realized that it did not suit us.
- Wrote more complex algorithm that constructs squares in a matrix (takes matrix and divides it into smaller squares, marks squares that meet a specified land coverage threshold, collects squares back to the starting square).
- Changed the algorithm to recursion, adding to it the ability to assign sizes to the smallest and largest squares, as well as the percentage of filling.
- Tested the algorithm on large matrices 10000x10000, 20000x20000.
- Added to the algorithm the saving of the coordinate indices of the upper left and lower right corners of each square in a separate list for further investigation.

Time spent: ~30h

# Next sprint plan
- Investigation of the obtained square indices.
- Application of machine learning algorithms depending on the requirements of the mentor.