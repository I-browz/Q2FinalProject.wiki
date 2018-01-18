import re
def solve_linear_equation ( equ ):
    """
    Given an input string of the format "3x+2=6", solves for x.
    The format must be as shown - no whitespace, no decimal numbers,
    no negative numbers.
    """
    match = re.match(r"(\d+)x\+(\d+)=(\d+)", equ)
    m, b, y = match.groups()
    m, b, y = float(m), float(b), float(y) # Convert from strings to numbers
    x = (y-b)/m
    print ("x = %f" % x)