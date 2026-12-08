**Credits to intnul (929338165783822337) for giving me an easier method to find this!!! Thanks for making this even better**

# LuaC_Step

search for string `Current asset id is %lld` (or `current identity`), first xref 
```c
    {
      LOBYTE(v7) = 1;
      sub_2464BB0(a1, a2: v7); // luaC_Step
    }
    v4 = *(_QWORD *)(a1 + 56) - 16LL;
LABEL_10:
    v8 = (const char *)(*(_QWORD *)v4 + 24LL);
    goto LABEL_11;
  }
  v8 = nullptr;
LABEL_11:
  v9 = v11;
  sub_1D4F3E0(a1: 0, a2: "%s %d", v8, (_DWORD)v11);
LABEL_13:
  if ( v9 == 5 && *((_QWORD *)&v11 + 1) != 0 )
    sub_1D4F3E0(a1: 0, a2: "Current asset id is %lld", *((_QWORD *)&v11 + 1)); // <-- you're theere
  return 0;
```

it'll just be under the lobyte

<details>

<summary><b>verify</b></summary>

soooo, takes 2 args, supposedly, inside of it scroll down and look for like

```c
        v24 = (double)v23;
      v25 = *(_DWORD *)(v2 + 19128) & 0x1F;
      v26 = *(double *)(v2 + 19168) - *(double *)(v2 + 19160);
      v27 = (*(_QWORD *)(v2 + 19136) - *(_QWORD *)(v2 + 19152)) >> 10;
      v28 = *(_DWORD *)(v2 + 4 * v25 + 19000);
      *(_DWORD *)(v2 + 4 * v25 + 19000) = v27;
      ++*(_DWORD *)(v2 + 19128);
      *(_DWORD *)(v2 + 19132) += v27 - v28;
      v29 = (__int64)(v24 / v19 * v26);
      v30 = ((double)(int)v27 * 0.405 + (double)*(int *)(v2 + 19132) * 0.24300000000000002) * 1024.0;
      v22 = *(_QWORD *)(v2 + 16);
      v31 = v21 - (__int64)v30 - v29;
      if ( v31 >= v22 )
      {
        v22 = v21 - (__int64)v30 - v29;
        if ( v31 > v21 )
          v22 = v21;
      }
```

i think thats good
  
</details>
