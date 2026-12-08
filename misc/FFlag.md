# GetFFlag

search for string `= Error-not-set`, first xref, scroll up:

```c
    v23 = 15;
    v5 = qword_897EB28;
    v6 = (volatile signed __int64 *)(qword_897EB28 + 64);
    sub_3523ED0(a1: qword_897EB28 + 64);
    sub_4F02DC0(a1: v5, a2: v3, a3: v21, a4: 0); // <-- getfflag located under sub with one arg and one of the args is qword_ or whatever, they add + 64 to it, so basically under sub_ with + 64 in it
    if ( *v6 != 3 || _InterlockedCompareExchange64(v6, 1, 3) != 3 )
      sub_9BB0(a1: v6);
    v7 = *((_QWORD *)v3 + 2);
    if ( *((_QWORD *)v3 + 3) >= 0x10u )
      v3 = *(const char **)v3;
    v8 = sub_8B3850(a1: a1 + 624, a2: v3, a3: v7);
    v9 = sub_8B2080(a1: v8, a2: "="); // <-- anchor 
    v10 = v21;
    if ( v23 >= 0x10 )
      v10 = (_QWORD *)v21[0];
    v11 = sub_8B3850(a1: v9, a2: v10, a3: v22);
    sub_8B2080(a1: v11, a2: "\\n");
    result = v23;
    if ( v23 >= 0x10 )
    {
      v13 = v21[0];
      v14 = v21[0];
      if ( v23 + 1 >= 0x1000 )
      {
        v13 = *(_QWORD *)(v21[0] - 8LL);
        v14 = v21[0] - v13;
        if ( (unsigned __int64)(v21[0] - v13 - 8) > 0x1F )
          sub_63F8140(a1: v13);
      }
      return sub_4EC5090(a1: v13, a2: v14);
    }
  }
  else
  {
    v15 = v3;
    if ( *((_QWORD *)v3 + 3) >= 0x10u )
      v15 = *(const char **)v3;
    v16 = sub_8B3850(a1: a1 + 624, a2: v15, a3: *((_QWORD *)v3 + 2));
    v17 = sub_8B2080(a1: v16, a2: "= Error-not-set");
    sub_8B2080(a1: v17, a2: "\\n");
    if ( *((_QWORD *)v3 + 3) >= 0x10u )
```

so the offset is 0x4F02DC0


# SetFFlag

search for string `_UniverseFilter`, first xref will be the setfflag

```asm
.rdata:000000000749EA48 aUniversefilter db '_UniverseFilter',0  ; DATA XREF: sub_4989CC0+163↑o
.rdata:000000000749EA48                                         ; .rdata:0000000006A58470↑o
```

so the offset is 0x4989CC0

# FFlagPointer

exists in file called flogdatabank.md, sorry for inconvinience 

# BooleanType

shift f4 and ctrl for ```FLog::ValueGetSet<bool>::`vftable'```

```asm
.rdata:0000000007054590 const FLog::ValueGetSet<bool>::`vftable' dq offset sub_4A404B0
.rdata:0000000007054590                                         ; DATA XREF: sub_4A3F680+16D↑o
```

so the offset is 0x7054590
