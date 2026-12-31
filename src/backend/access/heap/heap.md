# Heap

> src/backend/access/heap/

Handler

```c
executor
    heapam_handler.c
        GetHeapamTableAmRoutine
    heapam.c                /* CRUD */
        heap_beginscan	    /* begin relation scan */
        heap_rescan		    /* restart a relation scan */
        heap_endscan	    /* end relation scan */
        heap_getnext	    /* retrieve next tuple in scan */
        heap_fetch		    /* retrieve tuple with given tid */
        heap_insert		    /* insert tuple into a relation */
        heap_multi_insert   /* insert multiple tuples into a relation */
        heap_delete		    /* delete a tuple from a relation */
        heap_update		    /* replace a tuple in a relation with another tuple */
    heapam_visibility.c     /* tuple visibility rules */
    heaptoast.c             /* toast */
    hio.c                   /* page and io */
    pruneheap.c             /* prunt / HOT */
    visibilitymap.c         /* all-visible / frozen */
    vacuumlazy.c            /* vacuum */
    rewriteheap.c           /* CLUSTER */
```
