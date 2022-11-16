Please refer the following url.

https://docs.ansible.com/ansible/2.9/installation_guide/intro_installation.html

### Install Ansible on Ubuntu

```
sudo apt update
sudo apt -y install software-properties-common
```

Please select the geographic area in which you live. Subsequent configuration questions will narrow this down by presenting a list of cities, representing the time zones in which they are located.

  1. Africa  2. America  3. Antarctica  4. Australia  5. Arctic  6. Asia  7. Atlantic  8. Europe  9. Indian  10. Pacific  11. SystemV  12. US  13. Etc
Geographic area:　`6`

Please select the city or region corresponding to your time zone.

  1. Aden      8. Atyrau    15. Bishkek     22. Dhaka      29. Hebron       36. Jayapura   43. Khandyga      50. Magadan       57. Omsk        64. Qyzylorda  71. Singapore      78. Thimphu        85. Vientiane
  2. Almaty    9. Baghdad   16. Brunei      23. Dili       30. Ho_Chi_Minh  37. Jerusalem  44. Kolkata       51. Makassar      58. Oral        65. Rangoon    72. Srednekolymsk  79. Tokyo          86. Vladivostok
  3. Amman     10. Bahrain  17. Chita       24. Dubai      31. Hong_Kong    38. Kabul      45. Krasnoyarsk   52. Manila        59. Phnom_Penh  66. Riyadh     73. Taipei         80. Tomsk          87. Yakutsk
  4. Anadyr    11. Baku     18. Choibalsan  25. Dushanbe   32. Hovd         39. Kamchatka  46. Kuala_Lumpur  53. Muscat        60. Pontianak   67. Sakhalin   74. Tashkent       81. Ujung_Pandang  88. Yangon
  5. Aqtau     12. Bangkok  19. Chongqing   26. Famagusta  33. Irkutsk      40. Karachi    47. Kuching       54. Nicosia       61. Pyongyang   68. Samarkand  75. Tbilisi        82. Ulaanbaatar    89. Yekaterinburg
  6. Aqtobe    13. Barnaul  20. Colombo     27. Gaza       34. Istanbul     41. Kashgar    48. Kuwait        55. Novokuznetsk  62. Qatar       69. Seoul      76. Tehran         83. Urumqi         90. Yerevan
7. Ashgabat  14. Beirut   21. Damascus    28. Harbin     35. Jakarta      42. Kathmandu  49. Macau         56. Novosibirsk   63. Qostanay    70. Shanghai   77. Tel_Aviv       84. Ust-Nera
Time zone: `79`


```
sudo apt-add-repository --yes --update ppa:ansible/ansible
sudo apt install ansible
```
