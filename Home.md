Welcome to the lcltests wiki. 
The repo is a collection of simple LCL tests.

# Penmode
Testing canvas Pen.Mode drawing
The code goes as following

    Canvas.Pen.Mode:=pmCopy;
    Canvas.Pen.Color:=clBlue;
    Canvas.Rectangle( top_left_rectangle );
    
    Canvas.Pen.Mode:=pm; // the pen mode selected
    Canvas.Pen.Color:=clGreen;
    Canvas.Rectangle( bottom_right_rectangle );   

This is Windows test. Presumably Windows WS is the iconic one where everything works.
(which is not exactly true, yet still)
[[https://github.com/skalogryz/lcltests/blob/img/penmodetest.png|alt=penmode image]]


This is Carbon test (as of r55528)

(Note, that  string "pmCopy" is missing :( Apparently "BlendMode" should deactivated whenever drawing text ) 

[[https://github.com/skalogryz/lcltests/blob/img/penmodetest_carbon-55528.png|alt=penmode image]]

With a bit of Carbon-WS adjustments (r55553), we're getting results close to what Windows is doing.

[[https://github.com/skalogryz/lcltests/blob/img/penmodetest_carbon-fix2.png|alt=penmode image]]

