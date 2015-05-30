<tt>mirv_matte_method _**1**|2_</tt>

* **Default:** 1

# mirv_matte_method 1

Normal, use keying (see [[mirv_matte_setcolor|GoldSrc:mirv_matte_setcolor]] and [[GoldSrc:Matte Effects]]).

stream images:

world | entity
--- | ---
[![world stream](https://github.com/ripieces/advancedfx.org/blob/gh-pages/wiki/300px-Mdt_screen_world.jpg)](https://github.com/ripieces/advancedfx.org/blob/gh-pages/wiki/Mdt_screen_world.jpg) | [![entity stream](https://github.com/ripieces/advancedfx.org/blob/gh-pages/wiki/300px-Mdt_screen_entitiy.jpg)](https://github.com/ripieces/advancedfx.org/blob/gh-pages/wiki/Mdt_screen_entitiy.jpg)


# mirv_matte_method 2

Special / visibility matte / alpha matte.

stream images:

world | entity
--- | ---
[![world stream](https://github.com/ripieces/advancedfx.org/blob/gh-pages/wiki/300px-Hlae_Alpha_Matte_World.jpg)](https://github.com/ripieces/advancedfx.org/blob/gh-pages/wiki/Hlae_Alpha_Matte_World.jpg) | [![entity stream](https://github.com/ripieces/advancedfx.org/blob/gh-pages/wiki/300px-Hlae_Alpha_Matte_Entity.jpg)](https://github.com/ripieces/advancedfx.org/blob/gh-pages/wiki/Hlae_Alpha_Matte_Entity.jpg)


This mode is superior to keying in when it comes transparency and anti-aliasing.

The behavior from <tt>mirv_matte_method 1</tt> (see above) is altered as follows:

* World stream: Contains the full image now.
* Entity stream:
  * Everything that would have been drawn in the entity stream is drawn white
  * Everything that would have been masked is drawn black
  * Everything that would be hidden is hidden ([[mirv_matte_xray|GoldSrc:mirv_matte_xray]])

Leave [[mirv_matte_setcolor|GoldSrc:mirv_matte_setcolor]] and [[mirv_matte_setcolorf|GoldSrc:mirv_matte_setcolorf]] default (black).

# See also

* [[GoldSrc:Matte Effects]]
* [[GoldSrc:Commands]]
