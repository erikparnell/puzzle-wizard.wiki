# Prerequisites
* Image does not have overlapping pieces
* Image has monochromatic background
* Image is bird eyes view

# Functions

***
## Edge detection
### Edge detection function converts the RGB image to a grayscale image just displaying the edge lines of the pieces

## Piece maker
### Piece maker function uses 'findcountours' to assign a set of coordinates to the edges of each piece
* INPUTS = edge detection image
* OUTPUTS = numpy array of arrays (or whatever)

## [optional] Binary imager
### Binary image creator function creates a new image for each piece
* INPUTS = piece coordinate arrays
* OUTPUTS = binary image for each piece

## Corner detector
### Find the corner coordinates of the puzzle piece
* INPUTS = 
* OUTPUTS = 

## Side classifier
### Classify the sides as edge, innie, outie, etc.
* INPUTS = 
* OUTPUTS = 

## Center finder
### Find the center coordinates of the puzzle piece
* INPUTS =
* OUTPUTS = 


***

Puzzle Piece Class Object Attributes:
* Corners coordinates
* Centroid / center coordinates
* Side classications
* Corner piece yes/no
* Edge piece yes/no


OUTSIDE THE BOX APPROACHES:
* Piece Area centric approach
* Minimize unused area approach
* Use the box image to cross check

CORNER CASES:
* Puzzle in progress
* User incorrectly mates pieces before taking photo

PHASES:
1. Start with monochromatic pieces (i.e. back side)
2. Handle color side up / polychromatic pieces