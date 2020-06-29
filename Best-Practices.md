<ul>
 <li>Static Properties and Fields, if the value can change during runtime prefix the declaration with the ThreadStaticAttribute.</li>
 <li>When SubSonic.Linq is being used, if you need to reference anything in the System.Linq namespace setup an alias, I.E.: 
 <ul>
  <li>using SysLinq = System.Linq;</li>
  <li>SysLinq.IQueryable</li>
 </ul></li>
</ul>