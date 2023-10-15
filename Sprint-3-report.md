# Personal reports

**Alan Parik:**
- Helped teammates with GDAL installation.
- Wrote initial algorithm version that divides matrix of 0 and 1 into squares.
- Wrote algorithm optimization that uses threshold value to produce more smoother square grid border (how close square can be to the ground mask).
- Optimized existing algorithm that reads satellite photo and returns it as a matrix of numeric values.
- Merged Ilja's algorithm of generating square grid into satellite photo's reader algorithm which resulted in overall faster grid generation.

Time spent: ~21h


**Paula Pakina:**
- Installed GDAL.
- Tried to develop an algorithm that constructs squares in matrices, using the grid-based clustering approach.
- Optimized the recursion algorithm to take rectangular input instead of squares.
- Tested the recursion algorithm with different inputs.
- Updated README.

Time spent: ~20h


**Ilja Lastovko:**
- Installed GDAL.
- Wrote an algorithm that constructs squares in matrices (if this size square cannot be built, then two times smaller square is built).
- Tested the algorithm on more complex matrices, realized that it did not suit us.
- Wrote more complex algorithm that constructs squares in a matrix (takes matrix and divides it into smaller squares, marks squares that meet a specified land coverage threshold, collects squares back to the starting square).
- Changed the algorithm to recursion, adding to it the ability to assign sizes to the smallest and largest squares, as well as the percentage of filling.
- Tested the algorithm on large matrices 10000x10000, 20000x20000.
- Added to the algorithm the saving of the coordinate indices of the upper left and lower right corners of each square in a separate list for further investigation.

Time spent: ~30h

![Screenshot_2023-10-14_at_22 50 50](https://github.com/alpari01/iti0303-satelliidi-projekt/assets/92253748/b8e36290-ff0a-4adf-bc85-471e78c9536c)

# Next sprint plan
- Investigation of the obtained square indices.
- Application of machine learning algorithms depending on the requirements of the mentor.