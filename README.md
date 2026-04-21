# dapps-experiment

## Python dApp

### Github
https://github.com/wineslab/dApp-library/tree/a61f8419bb7664869290d7d52a33c99cc55611e7
### Commit
commit 856870910048cdeecfe2d1058fcd6207aeb8b992
### diff
```
diff --git a/src/spectrum/spectrum_dapp.py b/src/spectrum/spectrum_dapp.py
index 668941a..db2370d 100644
--- a/src/spectrum/spectrum_dapp.py
+++ b/src/spectrum/spectrum_dapp.py
@@ -5,6 +5,8 @@ dApp for Spectrum Sharing

 __author__ = "Andrea Lacava"

+from datetime import datetime 
+
 import threading
 import queue
 import time
@@ -368,6 +370,10 @@ class SpectrumSharingDApp(DApp):
         sample_count = indication_message["sampleCount"]
         timestamp = indication_message.get("timestamp", None)
         dapp_logger.debug(f"Received {sample_count} samples with timestamp {timestamp}")
+        value = int.from_bytes(iqs_raw[:8], byteorder='little', signed=True)
+        now = time.clock_gettime_ns(time.CLOCK_REALTIME)
+        print(f"Received {sample_count} samples with timestamp {value} {now} {now - value}")
+        return 

         # Convert raw bytes to numpy array
         iq_arr = np.frombuffer(iqs_raw, dtype=np.int16)
```

## dApp-libe3

### Github
https://github.com/wineslab/dApp-libe3/tree/a5661f6c01618c356b32ebff2abd202079b04452

### Commit
commit 92855e91035c02407be04bfb44b9ed6af701bbdc

## dApp-openairinterface5g

### Commit
commit e5fdbde9fef17860a84711dd3d5e7e907f62f60c

### diff
```
diff --git a/openair1/SCHED_NR/phy_procedures_nr_gNB.c b/openair1/SCHED_NR/phy_procedures_nr_gNB.c
index 50049e3bb3..535e8676fb 100644
--- a/openair1/SCHED_NR/phy_procedures_nr_gNB.c
+++ b/openair1/SCHED_NR/phy_procedures_nr_gNB.c
@@ -49,6 +49,26 @@
 //#define DEBUG_RXDATA
 //#define SRS_IND_DEBUG

+#include <time.h>
+static
+int64_t time_now_ns(void)
+{
+       struct timespec tms;
+
+       /* The C11 way */
+       /* if (! timespec_get(&tms, TIME_UTC))  */
+
+       /* POSIX.1-2008 way */
+       if (clock_gettime(CLOCK_REALTIME,&tms)) {
+               return -1;
+       }
+       /* seconds, multiplied with 1 million */
+       int64_t nanos = tms.tv_sec * 1000*1000000;
+       /* Add full microseconds */
+       nanos += tms.tv_nsec;
+       return nanos;
+}
+
 int beam_index_allocation(int fapi_beam_index, NR_gNB_COMMON *common_vars, int slot, int symbols_per_slot, int bitmap_symbols)
 {
   if (!common_vars->beam_id)
@@ -1137,14 +1157,26 @@ int phy_procedures_gNB_uespec_RX(PHY_VARS_gNB *gNB, int frame_rx, int slot_rx, N
 #ifdef E3_AGENT
   // Spectrum Listening Symbols
   c16_t **rxdataF_sen = gNB->common_vars.rxdataF[0];
-  if (nr_slot_select(&gNB->gNB_config, frame_rx, slot_rx) == NR_UPLINK_SLOT && slot_rx == 8) {
+
+  int slot_dir =  nr_slot_select(&gNB->gNB_config, frame_rx, slot_rx);
+  //printf("slot_dir %d slot_rx %d Step %d \n", slot_dir, slot_rx ,  __LINE__);
+
+  if (slot_dir == NR_UPLINK_SLOT && slot_rx == 9) {
     e3_sm_spectrum_control->sampling_counter++;
+    //printf("Step %d \n", __LINE__);
     if (e3_sm_spectrum_control->sampling_counter > e3_sm_spectrum_control->sampling_threshold) {
       const uint16_t n_symbols = (slot_rx % RU_RX_SLOT_DEPTH) * gNB->frame_parms.symbols_per_slot;
       // Extracting 12th symbol
       uint64_t symbol_offset = (n_symbols)*gNB->frame_parms.ofdm_symbol_size + (12) * gNB->frame_parms.ofdm_symbol_size;
       int32_t *rx_signal = (int32_t *)&rxdataF_sen[0][symbol_offset];

+      //printf("Sending data in tracer at line %d \n", __LINE__);
+      
+      int64_t tstamp = time_now_ns();
+      int64_t tmp;
+      memcpy(&tmp, rx_signal, sizeof(int64_t));
+      memcpy(rx_signal, &tstamp, sizeof(int64_t));
+      
       // for(int i = 0; i < gNB->frame_parms.ofdm_symbol_size; i++){
       //       LOG_D(E3AP, "i = %d, (%d  %d) \n",i, ((c16_t*) rx_signal)[i].r, ((c16_t*) rx_signal)[i].i);
       // }
@@ -1156,6 +1188,7 @@ int phy_procedures_gNB_uespec_RX(PHY_VARS_gNB *gNB, int frame_rx, int slot_rx, N
         T_INT(0),
         T_BUFFER(rx_signal, (gNB->frame_parms.ofdm_symbol_size) * sizeof(int32_t)));
       e3_sm_spectrum_control->sampling_counter = 0;
+      memcpy(rx_signal, &tmp, sizeof(int64_t));
     }
   }
 #endif // E3_AGENT
diff --git a/openair2/E3AP/config/e3_config.c b/openair2/E3AP/config/e3_config.c
index 0acc7565a7..c77030eb64 100644
--- a/openair2/E3AP/config/e3_config.c
+++ b/openair2/E3AP/config/e3_config.c
@@ -40,6 +40,10 @@ void e3_readconfig(e3_cmdline_config_t *config)
   int ret = config_get(config_get_if(), e3_params, sizeof(e3_params) / sizeof(*(e3_params)), E3CONFIG_SECTION);
   AssertFatal(ret >= 0, "configuration couldn't be performed\n");

+  // Leaking some memory...
+  config->link = strdup("zmq");
+  config->transport = strdup("ipc");
+
   LOG_I(E3AP,
         "this is the configuration extracted: link %s transport %s\n",
         config->link,
@@ -80,4 +84,4 @@ void validate_configuration(e3_cmdline_config_t *config)
     LOG_E(E3AP, "Wrong combination");
     abort();
   }
-}
\ No newline at end of file
+}
diff --git a/openair2/E3AP/service_models/spectrum_sm/spectrum_sm.c b/openair2/E3AP/service_models/spectrum_sm/spectrum_sm.c
index 91505eeaf7..b4ed962b08 100644
--- a/openair2/E3AP/service_models/spectrum_sm/spectrum_sm.c
+++ b/openair2/E3AP/service_models/spectrum_sm/spectrum_sm.c
@@ -19,6 +19,26 @@
 #include <signal.h>
 #include <unistd.h>

+#include <time.h>
+static
+int64_t time_now_ns(void)
+{
+       struct timespec tms;
+
+       /* The C11 way */
+       /* if (! timespec_get(&tms, TIME_UTC))  */
+
+       /* POSIX.1-2008 way */
+       if (clock_gettime(CLOCK_REALTIME,&tms)) {
+               return -1;
+       }
+       /* seconds, multiplied with 1 million */
+       int64_t nanos = tms.tv_sec * 1000*1000000;
+       /* Add full microseconds */
+       nanos += tms.tv_nsec;
+       return nanos;
+}
+
 // T-tracer constants
 #define DEFAULT_REMOTE_IP "127.0.0.1"
 #define DEFAULT_REMOTE_PORT 2021
@@ -284,13 +304,13 @@ static void *spectrum_sm_thread_main(void *context)
     }

     if (ctx->t_tracer_socket < 0 && wait_for_t_tracer_ready(ctx) < 0) {
-      LOG_E(E3AP, "[SPECTRUM] T-tracer became unavailable, stopping worker loop\n");
+      printf("[SPECTRUM] T-tracer became unavailable, stopping worker loop\n");
       break;
     }

     event e = get_event(ctx->t_tracer_socket, &ebuf, ctx->database);
     if (e.type == -1) {
-      LOG_W(E3AP, "[SPECTRUM] T-tracer connection lost\n");
+      printf("[SPECTRUM] T-tracer connection lost\n");
       pthread_mutex_lock(&ctx->lock);
       if (ctx->t_tracer_socket >= 0) {
         close(ctx->t_tracer_socket);
@@ -310,21 +330,21 @@ static void *spectrum_sm_thread_main(void *context)
       continue;
     }

-    LOG_D(E3AP,
-          "[SPECTRUM] IQ event received (sampling handled in PHY producer, threshold=%u)\n",
-          e3_sm_spectrum_control->sampling_threshold);
+    //printf(
+    //      "[SPECTRUM] IQ event received (sampling handled in PHY producer, threshold=%u)\n",
+    //      e3_sm_spectrum_control->sampling_threshold);

     uint8_t *encoded_data = NULL;
     size_t encoded_size = 0;
-    LOG_D(E3AP, "[SPECTRUM] Encoding indication from rxdata buffer (%d bytes)\n",
-          e.e[data_index].bsize);
+    //printf("[SPECTRUM] Encoding indication from rxdata buffer (%d bytes)\n",
+    //      e.e[data_index].bsize);
     int rc = spectrum_encode_indication(e.e[data_index].b,
                                         e.e[data_index].bsize,
                                         0,
                                         &encoded_data,
                                         &encoded_size);
     if (rc != E3_SUCCESS || !encoded_data) {
-      LOG_E(E3AP,
+      printf(
             "[SPECTRUM] Failed to encode indication (rc=%d, rxdata_size=%d)\n",
             rc,
             e.e[data_index].bsize);
@@ -336,19 +356,23 @@ static void *spectrum_sm_thread_main(void *context)
     uint32_t *dapp_ids = e3_agent_get_ran_function_subscribers(e3.agent,
                                                                 SPECTRUM_SM_RAN_FUNCTION_ID,
                                                                 &dapp_len);
-    LOG_D(E3AP, "[SPECTRUM] Found %zu subscribers for ran_function_id=%u\n",
-          dapp_len,
-          SPECTRUM_SM_RAN_FUNCTION_ID);
+    //printf("[SPECTRUM] Found %zu subscribers for ran_function_id=%u\n",
+    //      dapp_len,
+    //      SPECTRUM_SM_RAN_FUNCTION_ID);

     if (dapp_ids) {
       if (dapp_len > 0) {
         for (size_t i = 0; i < dapp_len; ++i) {
           e3_error_t emit_rc =
               e3_service_model_emit_indication(sm_handle, dapp_ids[i], SPECTRUM_SM_RAN_FUNCTION_ID, encoded_data, encoded_size);
+          int64_t now  = time_now_ns();
+          int64_t last = 0;
+          memcpy(&last, e.e[data_index].b, sizeof(int64_t));
+          printf("Elapsed time in the gNB %ld \n", now - last);
           if (emit_rc != E3_SUCCESS) {
-            LOG_E(E3AP, "[SPECTRUM] Failed to emit indication for dApp %u (err=%d)\n", dapp_ids[i], emit_rc);
+            printf("[SPECTRUM] Failed to emit indication for dApp %u (err=%d)\n", dapp_ids[i], emit_rc);
           } else {
-            LOG_D(E3AP, "[SPECTRUM] Emitted indication to dApp %u (%zu bytes)\n", dapp_ids[i], encoded_size);
+            //printf("[SPECTRUM] Emitted indication to dApp %u (%zu bytes)\n", dapp_ids[i], encoded_size);
           }
         }
       } else {
                                
```
