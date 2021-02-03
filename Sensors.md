# Sensors
The first thing our team needed to understand is the type of sensor that is going to be used for our project. We narrowed it down to four different sensors that we were going to look into: **Sonar, Lidar, Radar, and Infrared**.

## Sonar
* Sonar uses sound waves for navigation. It can detect variations in sound speed, however this could potentially mess up when walking near a loud object. Sonar does not take into account surface factors, such as a water surface. Generally, sonar is used in underwater applications rather than short(er) distances.

* Sonar generates a lot of noise feedback. It could potentially make a lot of noise for a sensor that will be mounted on some glasses, and could just be a very annoying thing to have. There is also problem with spotty feedback. Lots of small objects will generate a lot of small noise, which could disrupt the data.

![Sonar Waves](https://www.digikey.com/maker-media/9383c7e5-3968-489b-b885-62c5a1f682c6)

## Lidar
Lidar was originally the only type of sensor we were considering. It is used today in self-driving vehicles. Considering that it can calculate data points very rapidly was an extreme plus for the application.
* Lidar uses many laser beams to detect the distance between a sensor and an object. This type of sensor sends out many beams a second and brings in a lot of points at real time. Lidar also has a very long range of distance that it can cover. Lidar can also be used to find high resolution 3D images due to the quick mapping of the lasers.

* Lidar has trouble working in dense weathers such as fog, smoke, or rain. Lidar is also relatively expensive in comparison to other sensors.

![Lidar Sensors](https://assets.newatlas.com/dims4/default/948e148/2147483647/strip/true/crop/1000x667+0+0/resize/1200x800!/quality/90/?url=http%3A%2F%2Fnewatlas-brightspot.s3.amazonaws.com%2Farchive%2Fvelodyne-lidar-vls-128-sensor-2.jpg)

## Radar
Radar is used mostly today in air traffic and anti-defense systems. This type of sensor was added because we considered it to be a brother to Lidar.
* Radar is a classic form of getting data points. It has a very long range of operations. It can operate in most weather conditions. It can also find a wide array of objects.

* Radar loses on the finer details. It cannot produce a 3D object due to its wavelengths. The image will be more of a representation rather than a finer detailed object, which is not bad for the application but this tends to wonder if it will mess up an actual object vs some background noise. Radar also takes a significant amount of time to return nice data points.

![Radar Sensor](https://www.baumer.com/medias/sys_master/images-content/images-content/hfb/h5f/8901041061918/Allg-Technologiezeichnung-Radarsensoren-EN.png)

## Infrared
Infrared is useful for detecting heat signatures. This would be good if the application was only used for detecting people, but we need to detect all objects within the user's range. 
* Infrared can detect a wide area of objects. Infrared is also good for detecting when an object is moving. Its data points can be rapidly processed, but it needs a lot of data cleaning before its points are actually useful.

* Infrared is really inaccurate. It has a hard time detecting objects without a strong heat signature. Higher quality infrared sensors can also get pretty pricy. This is pretty bad for detecting anything up close.

![Infrared Sensor](https://www.americanscientist.org/sites/americanscientist.org/files/2012441346359028-2012-05WhiteF1.jpg)

# Conclusions

Our team decided to go with Lidar in the end. We think the benefits it gives will be the best for the application at hand, with the only downfalls being not being able to used in "harsher" weathers and its price point. Giving us the ability to seamlessly go from indoors to outdoors (in appropriate weather) will be the best for the job at hand.

Radar would be the second best, as it gives basically the same capabilities as Lidar, but on a more macro-scale.

Sonar and Infrared are not to be considered.

The two Lidar sensors we decided to try out were the [TF-Luna Micro Single Point Ranging Sensor](https://www.dfrobot.com/product-1995.html), and the [Matek Optical Flow & Lidar Sensor](https://www.progressiverc.com/products/matek-optical-flow-lidar-sensor?variant=34490941735047&utm_medium=cpc&utm_source=google&utm_campaign=Google%20Shopping&gclid=CjwKCAiAoOz-BRBdEiwAyuvA62Mh6RM31Y3-VP7jOI4pPeB4UDmJF2mPPcxeefZYmnwAxU8-3vnN2xoC8VIQAvD_BwE).
