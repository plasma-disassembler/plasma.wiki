Create a switch-jumptable
=========================

Switch statements which require a jumptable are not detected automatically.
We need to create manually the jumptable.

    $ reverse tests/others/switch.bin -i

 The analyzer cannot guess what `jmp rax` means.

    >> x main
    function main (.text) {
        int        var_4     = -0x4
        0x400506: push rbp
        0x400507: rbp = rsp
        0x40050a: rsp -= 16
        0x40050e: var_4 = 2
        # 0x400515: cmp dword ptr [rbp - 4], 0xa
        # 0x400519: ja 0x400564
        if (var_4 (unsigned) <= 10) {
            0x40051b: eax = var_4
            0x40051e: rax = *((rax*8) + off_400620)
            ret_0x400526:
            0x400526: jmp rax # STOPPED
        }
        ret_0x400564:
        0x400564: edi = asc_400613 "default"
        0x400569: call (.plt) puts
        0x40056e: nop
        0x40056f: eax = 0
        0x400574: leave
        0x400575: ret
    }

A jump-table at 0x400620 is set with 11 entries, an address is on 8 bytes.
The analyzer will re-analyze the current function.

    >> jmptable 0x400526 0x400620 11 8

Result : 

    >> x main
    function main (.text) {
        int        var_4     = -0x4
        0x400506: push rbp
        0x400507: rbp = rsp
        0x40050a: rsp -= 16
        0x40050e: var_4 = 2
        # 0x400515: cmp dword ptr [rbp - 4], 0xa
        # 0x400519: ja 0x400564
        if (var_4 (unsigned) <= 10) {
            0x40051b: eax = var_4
            0x40051e: rax = *((rax*8) + jmptable_400620)
            0x400526: jmp rax ; switch statement jmptable_400620
            ; case 10  jmptable_400620
            0x400558: edi = asc_400610 "10"
            0x40055d: call (.plt) puts
            0x400562: jmp ret_0x40056f
            ; case 5  jmptable_400620
            0x40054c: edi = unk_40060e "5"
            0x400551: call (.plt) puts
            0x400556: jmp ret_0x40056f
            ; case 4  jmptable_400620
            0x400540: edi = unk_40060c "4"
            0x400545: call (.plt) puts
            0x40054a: jmp ret_0x40056f
            ; case 3  jmptable_400620
            0x400534: edi = unk_40060a "3"
            0x400539: call (.plt) puts
            0x40053e: jmp ret_0x40056f
            ; case 2  jmptable_400620
            0x400528: edi = unk_400608 "2"
            0x40052d: call (.plt) puts
            0x400532: jmp ret_0x40056f
        } else {
            ; case 0, 1, 6, 7, 8, 9  jmptable_400620
            0x400564: edi = asc_400613 "default"
            0x400569: call (.plt) puts
            0x40056e: nop
        }
        ret_0x40056f:
        0x40056f: eax = 0
        0x400574: leave
        0x400575: ret
    }