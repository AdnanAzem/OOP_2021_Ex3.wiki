<ul>
  <li>Comparison of runtime of 4 different algorithms on a directed weighted graph between 2 implementations: our implementation in java (Ex2 
  project), our implementation in python (this project).<br>
  The four algorithms are:
  <ul style="list-style-type:circle;">
    <li>Load & Save</li>
    <li>Shortest_Path</li>
    <li>Center</li>
    <li>TSP</li>
  </ul>
  </li>
</ul>

<h3>100 Vertices</h3>
<table>
  <tr>
    <th>Implementation</th>
    <th>Load & Save</th>
    <th>Shortest_Path(98,15)</th>
    <th>Center</th>
    <th>TSP(20,50,96,30,2)</th>
  </tr>
  <tr>
    <th>java</th>
    <th>0.099 sec</th>
    <th>0.018 sec</th>
    <th>0.806 sec</th>
    <th>0.008 sec</th>
  </tr>
  <tr>
    <th>python</th>
    <th>0.036 sec</th>
    <th>0.002 sec</th>
    <th>0.163 sec</th>
    <th>0.010 sec</th>
  </tr>
</table>

<h3>250 Vertices</h3>
<table>
  <tr>
    <th>Implementation</th>
    <th>Load & Save</th>
    <th>Shortest_Path(13,223)</th>
    <th>Center</th>
    <th>TSP(20,240,17,30,159)</th>
  </tr>
  <tr>
    <th>java</th>
    <th>0.133 sec</th>
    <th>0.022 sec</th>
    <th>12.138 sec</th>
    <th>0.019 sec</th>
  </tr>
  <tr>
    <th>python</th>
    <th>0.088 sec</th>
    <th>0.003 sec</th>
    <th>0.879 sec </th>
    <th>0.018 sec</th>
  </tr>
</table>

<h3>500 Vertices</h3>
<table>
  <tr>
    <th>Implementation</th>
    <th>Load & Save</th>
    <th>Shortest_Path(250,22)</th>
    <th>Center</th>
    <th>TSP(20,50,100,30,200,0,400)</th>
  </tr>
  <tr>
    <th>java</th>
    <th>0.159 sec</th>
    <th>0.029 sec</th>
    <th>1 min 43 sec</th>
    <th>0.109 sec</th>
  </tr>
  <tr>
    <th>python</th>
    <th>0.179 sec</th>
    <th>0.009 sec</th>
    <th>3.494 sec </th>
    <th>0.073 sec</th>
  </tr>
</table>

<h3>750 Vertices</h3>
<table>
  <tr>
    <th>Implementation</th>
    <th>Load & Save</th>
    <th>Shortest_Path(3,666)</th>
    <th>Center</th>
    <th>TSP(20,50,100,30,200,0,400)</th>
  </tr>
  <tr>
    <th>java</th>
    <th>0.191 sec</th>
    <th>0.045 sec</th>
    <th>6 min 21 sec </th>
    <th>0.17 sec</th>
  </tr>
  <tr>
    <th>python</th>
    <th>0.27 sec</th>
    <th>0.005 sec</th>
    <th>7.697 sec</th>
    <th>0.109 sec</th>
  </tr>
</table>

<h3>1000 Vertices</h3>
<table>
  <tr>
    <th>Implementation</th>
    <th>Load & Save</th>
    <th>Shortest_Path(54,978)</th>
    <th>Center</th>
    <th>TSP(22,759,333,960)</th>
  </tr>
  <tr>
    <th>java</th>
    <th>0.2 sec</th>
    <th>0.046 sec</th>
    <th>14 min 54 sec</th>
    <th>0.040 sec</th>
  </tr>
  <tr>
    <th>python</th>
    <th>0.361 sec</th>
    <th>0.004 sec</th>
    <th>13.966 sec</th>
    <th>0.062 sec</th>
  </tr>
</table>

<h3>Load & Save:</h3>
<img src="https://github.com/AdnanAzem/OOP_2021_Ex3/blob/main/Pictures/Load%20%26%20Save.png" alt="Load & Save<t" width="900" height="600">

<h3>Shortest_path:</h3>
<img src="https://github.com/AdnanAzem/OOP_2021_Ex3/blob/main/Pictures/Shortest_path.png" alt="Shortest_path<t" width="900" height="600">

<h3>Center:</h3>
<img src="https://github.com/AdnanAzem/OOP_2021_Ex3/blob/main/Pictures/Center.png" alt="Center<t" width="900" height="600">

<h3>TSP:</h3>
<img src="https://github.com/AdnanAzem/OOP_2021_Ex3/blob/main/Pictures/TSP.png" alt="TSP<t" width="900" height="600">