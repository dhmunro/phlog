Hyper-volume of a Hyper-sphere
==============================

A brilliant [lecture by Grant Sanderson]( https://www.youtube.com/watch?v=fsLh-NYhOoU) has inspired me to revisit a classic math problem I have loved since high school: How do you compute the hyper-volume of a hyper-sphere?  Why should you care?  Sanderson begins with his answers to that question; I'll defer my answers to the end.  For now I will say only that trying to answer this question leads you on a journey that shows you the sort of intellectual challenge and beauty mathematics can provide - it's an antidote to the crushing boredom of working through a typical problem set for a math class.  This problem turns out to be like hitting a walk-off grand slam; those problem sets are like all the tedious workouts that put you in a position to hit it.

Technically, mathematicians call the interior of a sphere a "ball", reserving the word "sphere" for the surface or boundary of the ball.  The ball in $n$-dimensional space is called the $n$-ball.  However, the surface of the $n$-ball is called the $(n-1)$-sphere, because the surface has one fewer dimension than the interior.  So the solid interior of the ordinary 3D sphere is called the $3$-ball, while its surface, the sphere, is called the $2$-sphere, despite the fact that it is curved into three dimensions.  To compute the volume of the $n$-ball, which turns out to be
$$
\frac{\pi^{n/2}}{(n/2)!} r^n,
$$
requires that you take a mathematical journey.  There are fairly quick ways to reach the goal, but those paths require considerable knowledge of advanced calculus, and even if you have that knowledge, don't really give you much insight into *why* the result takes such a simple form.  Here, we take a much more leisurely path, using only simple ideas from high school geometry and algebra, which exhibit many of the tools mathematicians use daily.  You will get a glimpse of how a mathematician thinks on the job.

Most of the methods and ideas here are stolen straight from Sanderson's lecture - he's hard to improve upon.  However, there are a few places in his lecture where he zips through some points that cost me several hours of effort to feel really comfortable about.  In particular, his mention of a torus-like shape at 31:28 glosses over some very interesting details I'll clarify here.  In Sanderson's defense, my leisurely discussion is likely too long to cram into an hour lecture - I defer to his judgement on that point, since he is a far more talented lecturer than I ever was or could be.

You will need some high school algebra to follow along here; one of the points of this whole presentation is to illustrate mathematicians or scientists in general actually use algebra: The purpose of algebra is not to solve for unknowns (the impression you may have after high school algebra classes) but rather to accurately and concisely describe relationships among various quantities.  The equation itself is the usually the goal; solving it is usually beside the point.  We're trying to find a general technique you could use to answer a category of questions, not the answer to a particular question.

Popular interest in four dimensions likely traces back to the celebrity Einstein enjoyed in the early twentieth century for his four dimensional analysis of spacetime.  The mystique of time as a fourth dimension has almost a romantic appeal and has become thoroughly woven into modern culture.  But time is not one of the dimensions we will be talking about here.  Instead, you'll have to think about width, depth, and height as the first three items in an infinite progression of dimensions (as Arthur C. Clark hinted about the monolith in *2001: A Space Odyssey*).  The problem, of course, is that any additional orthogonal directions bear no relation to your experience of the stubbornly three dimensional space we actually inhabit.

## 2D: The circle

We'll assume you know that the perimeter of a circle (the $1$-sphere) of radius $r$ is $2\pi r,$ which just the definition of the irrational number $\pi=3.14159265358979...$  You also recall the area of that circle (the $2$-ball) is $\pi r^2.$  But here you need to understand precisely how that area formula is a logical *consequence* of the perimeter formula, because you'll be repeating that logic over and over as we work our way into higher dimensions.

The Pythagorean theorem gives you the equation of a circle in the $xy$-plane; a point $(x, y)$ is in or on the circle of radius $r$ whenever its distance from the center $(0, 0)$ is less than $r\!:$
$$
x^2 + y^2 \le r^2.
$$
The importance of such a formula is that it provides a precise description of the shape and size of a figure - a test to determine which points you are talking about.  For the circle this is clear enough without a formula, but as we move to higher dimensions and more abstract shapes, you will need to rely more and more on this kind of formula to be sure you understand exactly which points you are talking about.

Now imagine the the circle is inscribed in a polygon with a very large number of sides, so that each side is tangent to the circle.  If the number of sides is large enough, there will be no significant difference between the perimeter and area of this polygon and those of the circle - this is another argument we'll be repeating over and over.  Now the polygon consists of a large number of isosceles triangles.  The area of each triangle is half its base times its height, and the height of every triangle is the radius $r$ of the circle by construction.  We are interested only in the sum of the areas, which is very nearly the area of the circle.  Since their heights are all $r,$ this total area is half the sum of the bases times $r.$  But the sum of the bases is very nearly the perimeter of the circle, $2\pi r,$ so the total area is half of $2\pi r\cdot r$ or $\pi r^2.$

Thus, if you know the perimeter of a circle, you can figure out its area.  You will use an analogous construction to get from the size of the $(n-1)$-sphere to the size of its interior, the $n$-ball: Divide up the boundary into a very large number of tiny pieces, which naturally divides the interior into corresponding tiny pieces.  Summing an infinite number of infinitesimal pieces is the core idea of calculus.  We won't explicitly invoke any calculus here, but you have just *integrated* the function $2\pi r$ to get the function $\pi r^2.$

## 3D: The sphere

Since the square of the distance is $x^2 + y^2$ in two dimensions, by taking a 2D slice of 3D space perpendicular to the $xy$-plane and containing the line from $(0,0)$ to $(x,y),$ you see that the Pythagorean theorem chains very nicely into 3D - the square of the distance is just the sum of the square of all three coordinates.  Hence the points of a ball (the interior of a sphere) have coordinates
$$
x^2 + y^2 + z^2 \le r^2.
$$

This is how you can imagine dimensions beyond three: You begin by assuming there is a direction perpendicular to *every* direction you have used before, and consider the plane determined by this new direction and any single old direction.  In this 2D plane the new and old direction are perpendicular, so you treat this new 2D plane using all the familiar geometry of Euclid.  For example, the Pythagorean theorem lets you compute distances, and the sum of squares formula continues to chain nicely no matter how many new dimensions you add.  Adding one dimension at a time like this is you must understand the geometry of dimensions beyond three - you apply ordinary 2D plane geometry in the plane spanned by a single old direction and the new perpendicular direction.  In fact, this is the only way you can understand the geometry of even three dimensions - you think about orthogonal 2D slices - that's what you are doing every time you examine a 3D object by viewing from several directions!

Let's find the surface area of this sphere.  You know how to compute the area of rectangles - just multiply side lengths, base times height.  (A triangle is half a rectangle, a fact we already used to find the area of a circle.)  Consider a rectangle with base $2\pi r$ and height $2r,$ and therefore area $4\pi r^2.$

An argument you encounter fairly often studying math begins with, "Consider something unrelated to the problem you are trying to solve..."  It continues by pointing out some unexpected connection and uses the easy "consider" problem to answer the original hard problem.  This style of argument makes everyone uneasy because they wonder how the writer discovered the "hidden" connection in the first place.  There are two possible answers: The first is that the writer worked out the answer in some much more tedious but straightforward way, noticed that it had some unexpectedly simple form, and worked backwards to find a different starting point that would reach the answer without all the tedium.  The second is that the writer was just playing around randomly exploring the consequences of other ideas, and happened to notice the connection to this seemingly unrelated problem - in other words the hidden connection was a serendipitous discovery.

The relation between the area of this particular rectangle and the surface area of a sphere is probably a bit of both, but let's imagine that some ancient Greek (Archimedes of "Eureka!" fame for certain) was just playing around and noticed this rectangle has the amusing property that you can wrap it around the equator of a sphere of radius $r$ to make a right circular cylinder that (adding its endcaps) perfectly circumscribes the sphere.  The wrapping operation doesn't change area of this cylinder wall - it's the same as the original rectangle.

Now this Greek fellow notices a natural mapping of the points on the sphere to the points on the cylinder wall:  For any point $(x, y, z)$ on the sphere, draw a line from $(0, 0, z)$ on the axis of the cylinder through that point to the wall of the cylinder.

What does this mapping do to a tiny patch of the surface of the sphere near $(x, y, z)$?  Taking the axis of the cylinder to be north-south, latitude lines are lines of constant $z,$ which are circles of radius $r$ on the cylinder, but smaller circles of radius $\sqrt{r^2-z^2}$ on the sphere.  Longitude lines, meanwhile, are intersections of a plane determined by the axis $(0, 0, z)$ and the point $(x, y, z)$ and the surface of the sphere, which maps to a vertical (north-south) line on the cylinder wall.  Thus if we take our tiny patch to be the very nearly rectangular region between pairs of nearby latitude and longitude lines and containing the point $(x, y, z)$, it will map to a tiny rectangular patch on the cylinder wall.

If you study the geometry projected into the $xy$-plane, you see that in the east-west direction around the cylinder the patch rectangle is stretched by the factor $r/\sqrt{r^2-z^2},$ the ratio of the radius of the cylinder radius to the latitude circles (very nearly the same if the latitudes are close enough).  On the other hand, projecting into the plane of the (central) longitude line, you see that in the north-south direction, the patch is compressed by that same factor because the surface of the sphere is tilted relative to the cylinder wall.  Hence the area of the (very nearly) rectangular patch on the sphere is the same as the area of the (exactly) rectangular patch it maps to on the cylinder wall.  Since every tiny patch on the spherical surface has the same area as its image on the cylinder wall, the whole area of the spherical surface must be identical to the whole area of the cylindrical wall.  Eureka!

But the cylinder wall area is the same as our original rectangle, namely $4\pi r^2.$  Therefore, $4\pi r^2$ is the surface area of a sphere of radius $r.$

Knowing the surface area of the sphere, we can deploy the 3D analogue of our strategy for getting from the perimeter of the circle from its area:  Take those same tiny patches of the spherical surface, but now connect every point in the tiny patch by a radial line to the center of the sphere, to get a very narrow pyramid with height $r$ and the tiny patch as its base.  Now you may know that the volume of any pyramid is one third its height times the area of its base - we'll show you where that factor of three comes from later.  Since every one of our narrow pyramids has height $r,$ the sum of all their volumes - the volume of the whole ball - is simply the sum of all their base areas - the surface area of the whole sphere - for a total of $4\pi r^2 \cdot r/3.$  Thus the volume of a ball of radius $r$ is $4\pi r^3/3.$

To recap, we began with a $2\pi r$-by-$2r$ rectangle, wrapped it around the equator of a sphere, then radially mapped the surface of the sphere onto the resulting cylinder.  We showed that this mapping stretches any tiny patch of the spherical surface in the east-west direction by exactly the same factor as it compresses the patch in the north-south direction.  Thus the mapping preserves the area of every tiny patch of surface, which means that the area of the surface of the sphere equals the area of the wrapped rectangle, $4\pi r^2.$  Finally, dividing the entire surface of the sphere into tiny patches also divides its interior into narrow pyramids with each patch serving as base and all sharing height $r.$  Because the volume of each patch is a third its base times its height, the total volume must be the total surface area times $r/3,$ or $4\pi r^3/3.$

## Interlude: Hyper-cubes and hyper-pyramids

We're out of physical dimensions after the 3D sphere, so it's time to develop some intuition about the higher dimensional spaces that exist only in your imagination.  The simplest shapes to imagine are the hyper-cubes.  Just as you can divide any 2D surface into tiny squares and any 3D volume into tiny cubes, you can divide any $n$-dimensional volume into tiny $n$-cubes.  For any finite number of cubes, your division will have jagged edges, but if you use even tinier cubes, you can fill in any gaps between your stack of cubes and the actual shape you are trying to subdivide, making the discrepancy in $n$-volume as small as you please.  Counting near-infinite stacks of tiny $n$-cubes is really the only way you can define what $n$-volume means, because the $n$-cube is the only shape whose $n$-volume you know out of the gate: If the $n$-cube extends a distance $s$ in each of $n$ mutually perpendicular directions, we define its $n$-volume to be $s^n.$

We're actually going to start with an $n$-cube of side $2r$, which consists of the points satisfying:
$$
x_1^2 \le r^2 \quad\textrm{and}\quad x_2^2 \le r^2
\quad\textrm{and \quad...\quad and} \quad x_n^2 \le r^2,
$$
where $(x_1, x_2, ..., x_n)$ are the $n$ coordinates of a point in $n$-dimensional space; the $x_i$-directions are all perpendicular to each other.  We are centering the $n$-cube at the origin $(0, 0, ..., 0),$ where we will also center our $n$-ball.  Now the $n$-ball is just the locus of points within a distance $r$ of the origin, so by the chained Pythagorean theorem points in or on the $n$-ball satisfy:
$$
x_1^2 + x_2^2 + \quad...\quad + x_n^2 \le r^2.
$$

Notice that the surface of the $n$-cube consists of $2n$ $(n-1)$-cubes: Look at its formula above.  The surface faces come in pairs, one pair for each of the $n$ directions.  For example, the pair of faces at $x_n=\pm r$ satisfy
$$
x_1^2 \le r^2 \quad\textrm{and}\quad x_2^2 \le r^2
\quad\textrm{and \quad...\quad and} \quad x_{n-1}^2 \le r^2.
$$
Since there are $n$ directions, there are a total of $2n$ surface faces, a pair with $x_i=\pm r$ for each $x_i$-direction.

Now if you connect every point in one of these surface $(n-1)$-cubes by a straight line to the center point, you get an $n$-pyramid whose base is the surface $(n-1)$-cube, with an altitude $r$ in the direction perpendicular to the $(n-1)$-cube.  Now the $(n-1)$-cube face has $(n-1)$-volume $B=(2r)^{n-1}$ and altitude $r,$ and a total of $2n$ of these identical pyramids exactly fill the original $n$-cube of $n$-volume $2rB$ ($=(2r)^n$).  The $n$-volume of an individual $n$-pyramid with a base $(n-1)$-volume $B$ and altitude $r$ is therefore $Br/n.$  There are a few technical details remaining to show this same formula must apply to $n$-pyramids with any shape base, as long as the $(n-1)$-volume of that base is $B,$ but I'll leave those details for you to think through on your own.

Because the $n$-ball of radius $r$ occupies some fixed fraction, say $V_n,$ of the interior of the $n$-cube of side $2r,$ its $n$-volume must be $V_nr^n.$  Our end goal is to find that fraction $V_n$ for any $n.$  So far, you have found $V_2=\pi$ and $V_3=4\pi/3.$  In both those cases, you began by finding the $(n-1)$-volume of the $(n-1)$-sphere (that is, perimeter for $n=2$ and surface area for $n=3$).  Now the $(n-1)$-volume of the $(n-1)$-sphere must be some fixed fraction, say $S_{n-1},$ of the interior of the $(n-1)$-cube of side $2r,$ so the $(n-1)$-volume of the $(n-1)$-sphere is $S_nr^{n-1}.$  You already know $S_1=2\pi$ and $S_2=4\pi$, the $n$ equals $2$ and $3$ cases.

We use the same idea to get from $S_{n-1}$ to $V_n$ as we did for $n=2$ and $n=3.$  Divide the $(n-1)$-sphere into a very large number of small patches.  Connect all the points in each surface patch by a radial line to the center point $(0, 0, ..., 0),$ to make a very large number of narrow $n$-pyramids, each having one of the surface patches as a base, and all sharing the common altitude $r.$  If $B$ is the $(n-1)$-volume of one patch, then you just showed that the $n$-volume of that pyramid is $Br/n.$  Since the sum of the $(n-1)$-volumes of all the patches must be (very nearly) the $(n-1)$-volume of the whole $(n-1)$-sphere, you see that $V_nr^n = S_{n-1}r^{n-1}\cdot r/n,$ so that the fractions $V_n$ and $S_{n-1}$ are related by $$V_n = S_{n-1}/n$$ for any $n$-ball.

## nD: The $n$-ball

At last you're ready for the final push.  Remember for the $n=3$ case, we began with the mysterious $2r$-by-$2\pi r$ rectangle?  This rectangle turned out to have the same area ($2$-volume) as the $2$-sphere.  For the $n$-ball we'll begin with a special $(n-1)$-cylinder instead of a special rectangle.  This special cylinder is all the points satisfying
$$
x_{n-1}^2 \le (\pi r)^2 \quad\textrm{and}\quad
x_1^2 + x_2^2 + \quad...\quad + x_{n-2} \le r^2.
$$
($x_n$ can have any single value - this figure only occupies $n-1$ dimensions.) This is an $(n-1)$-dimensional cylinder analog, constructed by sweeping an $(n-2)$-ball of radius $r$ a distance $2\pi r$ in the $x_{n-1}$-direction, which is perpendicular to every direction in the $(n-2)$-ball.  Like the rectangle in the 3D case, its virtue is that you can easily calculate its $(n-1)$-volume: Just multiply the $(n-2)$-volume of the $(n-2)$-ball base by the $2\pi r$ height to find $2\pi V_{n-2} r^{n-1}.$

Also, like the rectangle in the 3D case, you can neatly wrap this $(n-1)$-cylinder around the $n$-ball by bending its $x_{n-1}$-direction into the circle in yet another additional perpendicular direction, the $x_n$-direction.  Since its unrolled length is $2\pi r,$ the perimeter of a circle in the $(x_{n-1}, x_n)$ plane, the rolled version snugly fits around this "equator" of the $n$-ball.  To make the set of points we are talking about unambiguous, this rolled $(n-1)$-cylinder is the locus of points in $n$-space where
$$
x_1^2 + x_2^2 + \quad...\quad + x_{n-2} \le r^2 \quad\textrm{and}\quad
x_{n-1}^2 + x_n^2 = r^2.
$$
It is an $(n-1)$-dimensional surface which touches the $n$-sphere only on the circle where $x_{n-1}^2 + x_n^2 = r^2$ and all other $x_i=0.$  Its $(n-1)$-volume is $2\pi V_{n-2} r^{n-1},$ just as it was before we bent it around into the $x_n$-direction.

The 4D version of this figure is the shape Sanderson calls a "torus" in his lecture, which I found very confusing at the time, and which I still find somewhat misleading.  Although a 3D torus is indeed a cylinder whose axis has been bent around into a circle, the direction you are bending the cylinder axis in is the same as one of the dimensions of the cylinder cross section.  Thus, the bending distorts the original cylinder, in the sense that line segments parallel to the unbent cylinder axis running from one endcap to the other are stretched or compressed by the bending operation, depending on their distance from the axis of the torus.

For the 4D version of our construction, however, the bending is in a direction perpendicular to the cylinder cross section, so that the bending does not distort the cylinder - lines running between endcaps all remain the same length, because they are all bent into circles of the same radius $r.$  One of the hardest things to visualize in 4D is that simple rotations do not have an axis line, but rather an axis plane that remains invariant.  (Additionally, most 4D rotations are complicated compounds with no axis at all, which have no analogue in 3D - they are compounds of 2D rotations.)  In any event, although our construction produces a cylinder whose axis is bent into a circle like a 3D torus, the bending into a fourth dimension does not distort the original 3D cylinder at all, making it quite unlike a torus.

Back to the general $n$-dimensional case.  There is again a natural mapping from every point $(x_1, x_2, ..., x_n)$ on our $(n-1)$-sphere (which is the locus of points where $x_1^2+x_2^2+...+x_n^2=r^2$) onto our rolled up $(n-1)$-dimensional cylinder.  (Note that both these figures are $(n-1)$-dimensional surfaces embedded in $n$-dimensional space.)  Namely, keep all the $x_i$ for $i\le n-2$ unchanged, but scale the both remaining two coordinates up by a factor of $$f = r/\sqrt{r^2-x_1^2-x_2^2-...-x_{n-2}^2},$$ which moves them from the sphere out to our rolled $(n-1)$-cylinder.

Analogously to what you did in the 3D case, you need to find out what this mapping does to the $(n-1)$-volume (the analogue of the surface area) of an small patch of the $(n-1)$-sphere surface centered around the point $(x_1, x_2, ..., x_n).$  Because of the symmetry of the figures, you really only need to consider a single point on the bending circle, say the point where $(x_{n-1}, x_n) = (r,0).$  Furthermore, all of the $x_i$-directions for $i\le n-2$ are indistinguishable for *both* the original $n$-sphere *and* the $(n-1)$-cylinder we've wrapped around it.  Hence, by symmetry, you only need to consider the points where only a single one of the remaining $n-2$ coordinates is non-zero, say $x_{n-2},$ is non-zero, assuming $x_i=0$ for all smaller $i.$  That is, you only need to figure out what happens to the $(n-1)$-volume of a small patch of the $(n-1)$-sphere surface centered on points with coordinates of the form $(0, ..., 0, x_{n-2}, \sqrt{r^2-x_{n-2}^2}, 0),$ where $x_{n-2}\le r^2,$ which map to the points $(0, ..., 0, x_{n-2}, r, 0)$ on the wrapped $(n-1)$-cylinder.

First, the mapping leaves all of the $x_i$ coordinates of any small patch of $n$-sphere surface near this point completely unchanged for any $i\le n-3.$   Hence in all those directions, the dimensions of any small patch remain unchanged.  So what happens to the patch in the remaining three dimensions?

The other three dimensions behave exactly as in the 3D case!  That is, choosing the wrapped $(n-1)$-cylinder reduces the nD case to the 3D case!  Specifically, any small surface patch on the $(n-1)$-sphere centered on $(0, ..., 0, x_{n-2}, \sqrt{r^2-x_{n-2}^2}, 0)$ gets stretched by a factor $f$ in the $x_n$-direction (east-west in the 3D case), but compressed by the same factor $f$ in the $x_{n-2}$-direction (north-south in the 3D case).  The $x_{n-1}$-direction is perpendicular to the wrapped $(n-1)$-cylinder, so the mapped patch has no extent at all in that direction.  Once again, the mapping compresses along one direction, but stretches by the same amount along a perpendicular direction - and leaves the dimensions of the patch unchanged in the other $n-3$ directions.

Since the mapping does not change the $(n-1)$-volume of any small patch of surface, the total $(n-1)$-volume of the $(n-1)$-sphere exactly equals the $(n-1)$-volume of the $(n-1)$-cylinder, even when it is unrolled back into $(n-1)$-dimensions.  Therefore,
$$
S_{n-1}r^{n-1} = 2\pi r \cdot V_{n-2}r^{n-2},
\quad\textrm{or}\quad S_{n-1} = 2\pi V_{n-2}.
$$
Since you already know $V_n = S_{n-1}/n,$ you have discovered that
$$
V_n = \frac{2\pi}{n} V_{n-2} = \frac{\pi}{n/2} V_{n-2}.
$$
Together with the relation between $V_n$ and $S_{n-1},$ and the fact you know both $V$ and $S$ for the 2D circle and 3D sphere, this recursion solves the problem of finding the formula for the hyper-volume of the hyper-ball and its hyper-sphere boundary in any number of dimensions.  The rest is just developing notation to be able to write this solution more compactly - you've already solved the original question.

## Factorials of half-integers

If $n$ is even, start from $V_2=\pi=\pi/1$ and work your way up to $V_4,$ $V_6,$ and so on until you reach $n.$  For even $n$ this results in multiplying $n/2$ factors:
$$
V_n = \frac{\pi}{n/2}\frac{\pi}{(n/2-1)}\frac{\pi}{(n/2-2)}...\frac{\pi}{1}
    = \frac{\pi^{n/2}}{(n/2)!}.
$$
Because of the factorial notation $(n/2)!$ this result for even $n$ looks very compact.

For odd $n$ things don't go so smoothly.  Now you have to work your way up from the $n=3$ case:
$$
V_n = \frac{\pi}{n/2}\frac{\pi}{(n/2-1)}\frac{\pi}{(n/2-2)}...\frac{\pi}{(3/2)(1/2)}.
$$
Note that the $n=3$ final term needs an additional factor of $1/2$ in its denominator, since $V_3=4\pi/3.$  There are a total of $(n-1)/2$ factors of $\pi$ in the numerator.  To make this look more like the even $n$ result, we can write
$$\pi^{(n-1)/2} = \pi^{n/2}/\sqrt{\pi}.$$
With the numerator written as $\pi^{n/2}$ the formula for odd $n$ begins to very much resemble the formula for even $n$:
$$
V_n = \frac{\pi^{n/2}}{(n/2)(n/2-1)(n/2-2)...(3/2)(\sqrt{\pi}/2)}.
$$
In fact, since the elementary definition of factorial only defines factorial for integer values, not half integer values, if we simply *defined* the $!$ notation to mean
$$
(n/2)! = (n/2)(n/2-1)(n/2-2)...(3/2)(\sqrt{\pi}/2)
$$
for odd values of $n,$ then we could write the formula for odd $V_n$ in exactly the same form as for even $V_n.$

This definition really only requires defining the single value $(1/2)!=\sqrt{\pi}/2$ because the factorial function is really defined by the recursion $x!=x\cdot(x-1)!,$ so our seemingly arbitrary definition of (n/2)! for odd $n$ is really quite consistent with the definition of factorial for even $n.$  The seemingly mysterious appearance of $\sqrt{\pi}$ in these half-integer factorials arises from our recursion for $V_n,$ which adds a single factor of $\pi$ whenever $n$ increases by $2,$ requiring an increase of $\sqrt{\pi}$ each time $n$ increases by $1,$ as captured by the $n/2$ power of $\pi$ in the $V_n$ formula.

In fact, there is a very beautiful theory for extending the factorial function to arbitrary real values, and even to complex number values, not just to half integers, which is due to Euler in the eighteenth century.  He is also the guy who figured out how to extend the operation of raising to a power, $x^n,$ to complex values of $n,$ using slightly simpler but closely related techniques as his extension of $n!$ to arbitrary complex values of $n.$  His factorial extension is called the gamma function.  Euler's factorial extension agrees precisely with our expression for $(n/2)!$ when $n$ is an odd integer.  In fact, the quickest path to our formula for $V_n$ is through Euler's factorial extension, which is well-known among mathematicians, but virtually unknown to anyone else.  And that shortcut path doesn't give you any insights about the geometry of higher dimensional spaces.

## Conclusions

I hope you haven't found this journey too exhausting - or at least can feel that whatever you learned from it was worth the effort.  Pure mathematics does not get much more beautiful than this, although like any other art, it takes some time to appreciate the beauty.  As Newton says, "it is the glory of geometry that from those few principles, brought from without, it is able to produce so many things."

One of the most interesting things about reading or listening to other people is the community you feel when you realize that the person at the other end has followed the same path through their mind as you have.  It doesn't really matter which of you found the path first - it's the sharing of ideas that's important.  This realization that you have shared thoughts with someone is particularly awe inspiring when the author lived centuries or millennia before you - say Euler or Euclid.  This feeling can happen with literary works, but there you can never be nearly as sure that you're thinking quite the same thing, because cultural contexts have changed so greatly.  But in mathematics, or other universal sciences, the shared mental bond can be very strong indeed - you *know* that some remarkable thing someone noticed and described a millennium ago is *precisely* what you have noticed - it's merely a matter of how you express the thought that differs, not the thought itself.

Closing where I began with Sanderson's lecture, even though I couldn't follow perfectly in real time, as I later re-traversed the mental path he showed me, I could tell he'd seen *exactly* what I was seeing - I'm quite sure that he'd followed essentially all of the lines of thought I've described here, even if he edited them out from his lecture, simply because I can imagine the editing choices he must have made in order to reduce everything he saw to a digestible presentation.  After all, in writing this, I had to make similar choices.  Again, the reason for this degree of certainty is because the mathematics exists completely independently of either of us.  The purpose of describing mathematical ideas is to understand other people's thoughts through what they noticed and thought important enough to mention.  Mathematics is about human connections and bonds.
