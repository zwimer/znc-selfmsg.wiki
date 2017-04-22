# How to modify this module to work with private buffers

When a _stable_ version of ZNC 1.7 is released, the following information will be used to modify this module to use private buffers.

The following function will intercept private buffers being sent to the user
```c++
EModRet OnPrivBufferStarting( CQuery & Query, CClient & Client ) override;
```
This function can be overridden to do something similar to what the overridden OnChanBufferStarting function (shown below) currently does
```c++
EModRet OnChanBufferStarting( CChan & ch, CClient & cli ) override;
```

As you probably noticed, the arguments of the two functions are different so the code cannot be exactly the same. Instead of a CChan we are given a CQuery. The functionality of our module shouldn't change too much since the CQuery also has a CBuffer and similar functions to interact with it. The most drastic change however will be in getting the hostmask. Currently, the following line is used to get the user's hostmask
```
ch.FindNick(cli.GetNick())->GetHostMask();
```

Unfortunately, the CQuery does not provide anyway to find the user's nick... At least not publicly. The CQuery has the following private variable:
```c++
CIRCNetwork* m_pNetwork;
```

The CIRCNetwork class has a function called GetIRCNick() which we hope will grant us the nick name we need. Unfortunately, the documentation for this function was fairly poor for ZNC 1.7, as to be expected as it has yet to be released, so when the time comes, additional exploration of this class may be required.

At this point you may be wondering how a private variable will help us, as we cannot access this. The answer is simple: we *can* access it, and not through any unstable compiler dependent hacks, but by a standard compliment hack! To do so, we can do something similar to the following:
```c++
// Imagine this is the CQuery
class Point {
public:

    // Constructor
    Point() : m_i(0) {}

private:

    // Imagine this is the CIRCNetwork* m_pNetwork;
    int m_i;
};

// A structure used to rob Point of m_i
template<typename Tag, typename Tag::type M>
struct Rob {
    friend typename Tag::type get(Tag) {
        return M;
    }
};

// A helper structure used to hold a pointer to the stolen m_i
struct Point_f {
    typedef int Point::*type;
    friend type get(Point_f);
};

// Rob a Point of m_i and give it to a Point_f
template struct Rob<Point_f, &Point::m_i>;
```

Now, to use this code and actually change the stolen private variables, we can do the following

```c++
// A function used to change the stolen m_i
void ChangePrivate ( Point &i, int x) {
    i.*get(Point_f()) = x;
}

// Change the point
void main() {

    // Create a point
    Point p;

    // Change m_i of p to 4
    ChangePrivate( p , 4 );
}
```

Once we had done this and have the user's nickname as a CNick, we can simply request the user's hostmask with the GetHostmask() member function as follows
```c++
// CNick myNick
myNick->GetHostMask();
```