sigh, they changed it again.

# luaF_FreeProto

NO STRING, take luaC_step offset, without it you can't proceed (i have guide on it), decompile luaC_step

```c
  int v30; // ecx
  double v31; // xmm2_8
  double v32; // xmm1_8
  __int64 v33; // rcx
  double v34; // xmm0_8
  unsigned __int64 v35; // rax
  void (__fastcall *v36)(__int64, _QWORD); // rax

  v2 = *(_QWORD *)(a1 + 56);
  v5 = *(_QWORD *)(v2 + 80) - *(_QWORD *)(v2 + 72);
  v6 = *(void (__fastcall **)(__int64, _QWORD))(v2 + 1640);
  v7 = *(_DWORD *)(v2 + 68) * *(_DWORD *)(v2 + 64) / 100;
  if ( v6 != nullptr )
    v6(a1, a2: 0);
  if ( *(_BYTE *)(v2 + 57) == 0 )
  {
    v8 = sub_2646D70();
    v9 = *(_BYTE *)(v2 + 57) == 0;
    *(double *)(v2 + 21872) = v8;
    if ( v9 )
    {
      v10 = sub_2646D70();
      *(double *)(v2 + 22176) = v10;
      *(double *)(v2 + 22168) = v10 - *(double *)(v2 + 21960);
    }
  }
  v11 = sub_2646D70();
  if ( a2 != 0 && v5 * *(int *)(v2 + 68) / 0x64 > v7 )
    v7 = v5 * *(int *)(v2 + 68) / 0x64;
  v12 = *(unsigned __int8 *)(v2 + 57);
  v13 = sub_26158C0(a1, a2: v7); // <-- find this
  v14 = sub_2646D70() - v11;
  if ( v12 != 0 )
  {
    if ( v12 != 1 && v12 != 2 )
    {
      if ( v12 == 3 )
      {
        *(double *)(v2 + 22248) = v14 + *(double *)(v2 + 22248);
      }
      else if ( v12 == 4 )
      {
        *(_QWORD *)(v2 + 22328) += v13;
        *(double *)(v2 + 22296) = v14 + *(double *)(v2 + 22296);
        if ( a2 != 0 )
```

basically, look for scond rva that is above != 0 and above if block, then, double click that, in that function scroll till the very end

```c
            }
            return v4;
          }
          v9 = v2 + 104;
          if ( *(_QWORD *)(v2 + 104) != 0 || (v9 = v2 + 1208, *(_QWORD *)(v2 + 1208) != 0) )
          {
            v10 = sub_2395590(a1, a2: v9, a3: v4, a4: a2, a5: -1); // <-- this
          }
          else
          {
            v11 = *(int *)(v2 + 14400);
            if ( (int)v11 >= 8 )
            {
              v8 = 1;
              goto LABEL_17;
            }
            v12 = (_QWORD *)(336 * v11 + v2 + 12040);
            if ( *v12 == 0 )
            {
              *(_DWORD *)(v2 + 14400) = v11 + 1;
              goto LABEL_17;
            }
            v10 = sub_2395590(a1, a2: (_DWORD)v12, a3: v4, a4: a2, a5: (int)v11 + 5); // <-- or this 
          }
          v4 = v10;
LABEL_17:
          if ( v4 >= a2 )
          {
            if ( v8 == 0 )
              return v4;
            goto LABEL_19;
          }
        }
      }
      break;
    default:
      break;
  }
  return v4;
```

in there scroll to the very bottom

```c
          }
          else
          {
            sub_2463260(a1, a2: v15, a3: v5); // search for this, it will be over if ( --v__ == 0 ), which is also the last rva in the function
            if ( --v23 == 0 )
            {
LABEL_16:
              v6 = v31;
              v9 = ((int)v15 - v28) / (int)v12 + 1;
              goto LABEL_31;
            }
          }
        }
        v15 += v12;
        if ( v15 == v16 )
          goto LABEL_29;
      }
    }
LABEL_30:
    v9 = ((int)v16 - (int)v14) / (int)v10;
LABEL_31:
    a4 = v32;
    a2 = v30;
    v8 = a5;
    goto LABEL_32;
  }
  return a3;
```

literally the last rva in that fuction, double click that

```c
        a4: *(unsigned __int8 *)(a2 + 2));
      v8 = 136;
      return sub_25A8920(a1, a2, a3: v8, a4: *(unsigned __int8 *)(a2 + 2), a5: a3);
    case 0xA:
      return sub_258D190(a1, a2);
    case 0xB:
      v32 = *(_QWORD *)(a2 + 40);
      if ( v32 != 0 )
        sub_25A8870(
          a1,
          a2: v32,
          a3: 16LL * (unsigned int)(*(_DWORD *)(a2 + 92) - *(_DWORD *)(a2 + 88)),
          a4: *(unsigned __int8 *)(a2 + 2));
      v33 = *(_QWORD *)(a2 + 64);
      if ( v33 != 0 )
        sub_25A8870(
          a1,
          a2: v33,
          a3: 8LL * (*(_DWORD *)(a2 + 92) - (unsigned int)*(unsigned __int8 *)(a2 + 104)),
          a4: *(unsigned __int8 *)(a2 + 2));
      v8 = 112;
      return sub_25A8920(a1, a2, a3: v8, a4: *(unsigned __int8 *)(a2 + 2), a5: a3);
    case 0xC:
      v34 = *(_QWORD *)(a2 + 32);
      if ( v34 != 0 )
        sub_25A8870(a1, a2: v34, a3: 16LL * *(unsigned int *)(a2 + 24), a4: *(unsigned __int8 *)(a2 + 2));
      goto LABEL_60;
    case 0xD:
      return result;
    case 0xE:
      return sub_2587E10(a1, a2); // luaF_Freeprot
    case 0xF:
LABEL_60:
      v8 = 40;
      return sub_25A8920(a1, a2, a3: v8, a4: *(unsigned __int8 *)(a2 + 2), a5: a3);
    default:
      return (unsigned int)*(unsigned __int8 *)(a2 + 1) - 4;
  }
```

under case 0xE which is under return result;

so after all of this, you were able to find luaF_freeproto. Good job, and if you failed to, just dm me idfk

so the offset is 0x261D6B0

<details>
<summary><b>verify</b></summary>

3 args, ypu

```c
__int64 __fastcall sub_25C5110(__int64 a1, __int64 a2, __int64 a3)
{
  __int64 v6; // rcx
  __int64 v7; // rcx
  __int64 v8; // rcx
  __int64 v9; // rdx

  sub_25C93C0(a1, a2: *(_QWORD *)(a2 + 40), a3: 4LL * *(int *)(a2 + 168), a4: *(unsigned __int8 *)(a2 + 2));
  sub_25C93C0(a1, a2: *(_QWORD *)(a2 + 72), a3: 8LL * *(int *)(a2 + 160), a4: *(unsigned __int8 *)(a2 + 2));
  sub_25C93C0(a1, a2: *(_QWORD *)(a2 + 32), a3: 16LL * *(int *)(a2 + 172), a4: *(unsigned __int8 *)(a2 + 2));
  v6 = *(_QWORD *)(a2 + 16);
  if ( a2 + 16 != v6 )
    sub_25C93C0(a1, a2: a2 - v6 + 16, a3: *(int *)(a2 + 164), a4: *(unsigned __int8 *)(a2 + 2));
  sub_25C93C0(a1, a2: a2 + *(_QWORD *)(a2 + 8) + 8LL, a3: 24LL * *(int *)(a2 + 152), a4: *(unsigned __int8 *)(a2 + 2));
  sub_25C93C0(a1, a2: *(_QWORD *)(a2 + 88) ^ (a2 + 88), a3: 8LL * *(int *)(a2 + 144), a4: *(unsigned __int8 *)(a2 + 2));
  v7 = *(_QWORD *)(a2 + 128);
  if ( a2 + 128 != v7 )
    sub_25C93C0(a1, a2: a2 - v7 + 128, a3: *(int *)(a2 + 168), a4: *(unsigned __int8 *)(a2 + 2));
  if ( *(_QWORD *)(a2 + 104) != 0 )
    (*(void (__fastcall **)(__int64, __int64))(*(_QWORD *)(a1 + 24) + 1768LL))(a1, a2);
  v8 = *(_QWORD *)(a2 + 96);
  if ( v8 + a2 + 96 != 0 )
    sub_25C93C0(a1, a2: v8 + a2 + 96, a3: *(int *)(a2 + 140), a4: *(unsigned __int8 *)(a2 + 2));
  v9 = *(_QWORD *)(a2 + 176);
  if ( v9 != 0 )
    sub_25C93C0(a1, a2: v9, a3: 16LL * *(unsigned int *)(a2 + 184), a4: *(unsigned __int8 *)(a2 + 2));
  return sub_25C9470(a1, a2, a3: 216, a4: *(unsigned __int8 *)(a2 + 2), a5: a3);
}
```
g
  
</details>
