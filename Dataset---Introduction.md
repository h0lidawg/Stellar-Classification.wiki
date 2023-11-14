### Some background ###
I acquired this dataset from Kaggle, and it was sourced from the Sloan Digital Sky Survey (SDSS). Essentially, my goal is to classify whether a stellar object is a star, a quasar, or a galaxy based on its spectral qualities. Stellar classification in astronomy is the classification of stars according to their spectral properties. One of the most basic yet essential classification systems used in astronomy is that of galaxies, quasars, and stars. 

### Features of the dataset ###
The dataset was last updated 2 years ago. It has 100,000 different instances of observations taken by the SDSS, with 17 feature columns for each stellar object. Some feature columns include spectral qualities like redshifts, right and left ascension angles, infrared filters, and more. 

### Explanation of feature columns ###
Many of the feature columns in datasets like these often have unclear names. It's important to understand each one before going into the code too much. Below are feature columns of the dataset most relevant to the photometric classification of celestial bodies. Other features of each instance in this dataset include features like field_ID and MJD have no impact on the classification of stellar objects, and are just descriptors. 

** Class: ** Refers to a galaxy, star or quasar object

**Alpha (α):** This refers to the Right Ascension angle. Right Ascension is one of the two components of equatorial coordinates used in astronomy. It is similar to the longitude on Earth, but instead of measuring in degrees, it's measured in hours, minutes, and seconds. It's used to specify an object's east-west position in the sky, along the celestial equator. The α value represents the object's position along the east-west direction at a specific epoch (J2000 epoch is a standard reference epoch in astronomy).

**Delta (δ):** This refers to the Declination angle. Declination is the other component of equatorial coordinates. It is similar to latitude on Earth but measured in degrees. Declination specifies an object's north-south position in the sky, relative to the celestial equator. The δ value represents the object's position along the north-south direction at the J2000 epoch.

**Redshift:** Represents how much an astronomical object's light has shifted towards longer wavelengths, typically as a result of the universe's expansion or the object's relative speed. Important details about an object's speed, distance, and the universe's expansion are revealed by the redshift value. 

** Features u, g, and r **  = Ultraviolet filter in the photometric system, Green filter in the photometric system, Red filter in the photometric system

** Near infrared filter (i):** In astronomy, near-infrared filters are often used to study objects with obscured or faint optical emission.

** Infrared filter (z):** Infrared filters are commonly used in astronomy to study objects that emit predominantly in the infrared, such as interstellar dust, cool stars (red dwarfs), young stellar objects (protostars), and dying stars. Very very relevant to the classification of stars.

The way all these filters work toward classification of stellar objects is they often reveal chemical compositions and temperatures of objects from their colours, brightness, physical behaviours of the object, and more.


