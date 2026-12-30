##### *@Edgarruiz8585*
diff --git a/src/session.c b/src/session.c
index d13f995..26f953e 100644
--- a/src/session.c
+++ b/src/session.c
@@ -36,6 +36,7 @@ struct pool_head *pool2_session;
 void session_free(struct session *s)
 {
 	struct http_txn *txn = &s->txn;
+	struct proxy *fe = s->fe;
 
 	if (s->pend_pos)
 		pendconn_free(s->pend_pos);
@@ -45,23 +46,23 @@ void session_free(struct session *s)
 		pool_free2(pool2_buffer, s->rep);
 
 	if (txn->hdr_idx.v != NULL)
-		pool_free2(s->fe->hdr_idx_pool, txn->hdr_idx.v);
+		pool_free2(fe->hdr_idx_pool, txn->hdr_idx.v);
 
 	if (txn->rsp.cap != NULL) {
 		struct cap_hdr *h;
-		for (h = s->fe->rsp_cap; h; h = h->next) {
+		for (h = fe->rsp_cap; h; h = h->next) {
 			if (txn->rsp.cap[h->index] != NULL)
 				pool_free2(h->pool, txn->rsp.cap[h->index]);
 		}
-		pool_free2(s->fe->rsp_cap_pool, txn->rsp.cap);
+		pool_free2(fe->rsp_cap_pool, txn->rsp.cap);
 	}
 	if (txn->req.cap != NULL) {
 		struct cap_hdr *h;
-		for (h = s->fe->req_cap; h; h = h->next) {
+		for (h = fe->req_cap; h; h = h->next) {
 			if (txn->req.cap[h->index] != NULL)
 				pool_free2(h->pool, txn->req.cap[h->index]);
 		}
-		pool_free2(s->fe->req_cap_pool, txn->req.cap);
+		pool_free2(fe->req_cap_pool, txn->req.cap);
 	}
 
 	if (txn->uri)
@@ -72,6 +73,24 @@ void session_free(struct session *s)
 		pool_free2(pool2_capture, txn->srv_cookie);
 
 	pool_free2(pool2_session, s);
+. @Edgarruiz8585
+	/* We may want to free the maximum amount of pools if the proxy is stopping */
+	if (unlikely(fe->state == PR_ST)) {
+		if (pool2_buffer)
+			pool_flush2(pool2_buffer);
+		if (fe->hdr_idx_pool)
+			pool_flush2(fe->hdr_idx_pool);
+		if (pool2_requri)
+			pool_flush2(pool2_requri);
+		if (pool2_capture)
+			pool_flush2(pool2_capture);
+		if (pool2_session)
+			pool_flush2(pool2_session);
+		if (fe->req_cap_pool)
+			pool_flush2(fe->req_cap_pool);
+		if (fe->rsp_cap_pool)
+			pool_flush2(fe->rsp_cap_pool);
+	}
 }
 


 

####  Documentation for new audit log events for custom patterns forn secret scanning.
You can <ruizariasedgarmanuel@gmail.com> export the log as JSON data or a comma-separated value (CSV) file with the **Export_versions:
  ghec: '*default*'
  ghes: '>3.7'
  ghae: '**>3.7'** dropdown menu# Reference: #6615.
versions:
  ghec: '**default*'
  ghes: '>=3.5'
  ghae: '>= 3.5'{
  "mediaType": "application/vnd.dev.sigstore.bundle.v0.3+json",
  "verificationMaterial": {
    "tlogEntries": [
      {
        "logIndex": "4591210211",
        "logId": {
          "keyId": "wNI9atQGlz+VWfO6LRygH4QUfY/8W4RFwiT5i5WRgB0="
        },
        "kindVersion": {
          "kind": "dsse",
          "version": "0.0.1"
        },
        "integratedTime": "1798257965",
        "inclusionPromise": {
          "signedEntryTimestamp": "MEYCIQCh8KHUW8ISQRXW5+e/OrtuI6Dvcd5BrSgXb4pFnUqCFwIhAJi3sSFgW9mrAdZBxAr0G+nPrvEf/F791yA1f0xKqhqg"
        },
        "inclusionProof": {
          "logIndex": "244145425",
          "rootHash": "BqO96uDINVMrVtWOw/ir/yhhQXqvdW9TgmGebSFmnqw=",
          "treeSize": "244145426",
          "hashes": [
            "jxeszvhPz5AOZObZhHNLjBHjegOvLR1My9s8mD4cscU=",
            "OUCONWicCGsa795DRSfrRBQqT8KUHnRbRxewVKlO7Lk=",
            "/ojVKiWXho+Zvr5v3mjEF2Kmg7+9yAEU7h183l9rLO8=",
            "N+erNemGBBz9iAfDGMiey2nqhUUACFTZM8uo3rAZ6bU=",
            "/07zLZFBAVtt8Qx8ThaPVAQrDdANI8G5HGn0l6qFLA4=",
            "QkHd3zqUIRFqlqdDDKwVrF9NaXnh+L/AVvmAYEESstc=",
            "fyYwJVSQTqG5L7tsAUW61YKc75mnETckwrHuonUSCtg=",
            "VMCEpubGZ95Zo/iuqFxElvMaB9fxAkr7McA5qdRwoQ4=",
            "OIN5ieaYQCq43/i7xVsPePolaVU2N/xm0btPlAgT8WY=",
            "hHHeMWwOuLPRHfHZd3FDqieNBfOsreFQbOsIJUbCL6w=",
            "ztN9ZZlgrjpWBj/BQIVBPJ0a1v6MPYXmlQeyqgkhKQ4=",
            "06E2sKMQsEiS/3Jm7l8KxR0Mxs5MDywHEhcsITQdHks=",
            "RvotKjF0rkKBW5hGrexeBSmXebuBgZcefR/nGtebKSo=",
            "ZKHphMcJ6pVLak63JHFdYvmO6L2P6tHVXCEq2QXIXaU="
          ],
          "checkpoint": {
            "envelope": "rekor.sigstore.dev - 4550998590437189948\n244145426\nBqO96uDINVMrVtWOw/ir/yhhQXqvdW9TgmGebSFmnqw=\n\n— rekor.sigstore.dev wNI9ajBEAiBlAsQvYFrzjlqPoSDg6leuCzCoRCrgdd175YfnHol3PwIgbo1476NDAubJsi1jPvXUvGsiopxBlai+GndUwbYsK1c=\n"
          }
        },
        "canonicalizedBody": "eyJhcGlWZXJzaW9uIjoiMC4wLjEiLCJraW5kIjoiZHNzZSIsInNwZWMiOnsiZW52ZWxvcGVIYXNoIjp7ImFsZ29yaXRobSI6InNoYTI1NiIsInZhbHVlIjoiZDNmZGI0MzRiNzk3M2M2YjI5OTFmNWM2YmEyY2E4NjNhZTcwYzE4MTRjNDkzZjA0OWRhM2JmOTY4MmNiNTA2YSJ9LCJwYXlsb2FkSGFzaCI6eyJhbGdvcml0aG0iOiJzaGEyNTYiLCJ2YWx1ZSI6IjY1ZTI3MWVjYWEzN2MzMDM0NTdkZmI4ZmY2ZjBjZWNhNGY1NTc0ZGU3ZTdlNzUxYWY5OTFmZGNhZmQyZThkNmUifSwic2lnbmF0dXJlcyI6W3sic2lnbmF0dXJlIjoiTUVZQ0lRQ0VycDRFby9HMHNsYjF6OHM1bDA3YTdHUmVSSStxbVR3SElhcVRRYTI1NEFJaEFJbVdNT2UrcEZkYkJraUhoZXVTRXdyQWxYWWVmd2tyc0RFTDA3Y0RUQWVEIiwidmVyaWZpZXIiOiJMUzB0TFMxQ1JVZEpUaUJEUlZKVVNVWkpRMEZVUlMwdExTMHRDazFKU1VoemFrTkRRbnBwWjBGM1NVSkJaMGxWV1ZvMWRuVkxSWEp2ZW1kU2FqaFZja3B5ZFd3NWFXSnhWRzg0ZDBObldVbExiMXBKZW1vd1JVRjNUWGNLVG5wRlZrMUNUVWRCTVZWRlEyaE5UV015Ykc1ak0xSjJZMjFWZFZwSFZqSk5ValIzU0VGWlJGWlJVVVJGZUZaNllWZGtlbVJIT1hsYVV6RndZbTVTYkFwamJURnNXa2RzYUdSSFZYZElhR05PVFdwWmVFMXFTVEpOUkZGM1RtcEJNVmRvWTA1TmFsbDRUV3BKTWsxRVVYaE9ha0V4VjJwQlFVMUdhM2RGZDFsSUNrdHZXa2w2YWpCRFFWRlpTVXR2V2tsNmFqQkVRVkZqUkZGblFVVXhWVE1yUVZKVFUxTkNkREo0YW5KUksyUmxORmxuTWtOc2RGRlhjaXRLT0VvNVZIY0tLM0IwVGlzeGEyRTNhbmt5U1ZaMVRqZHhRMFV5WmsxUmNuaERkaTlhVDBaNmRGQm9kVFVyWWxGdmVYWkdaRXBqWWt0UFEwSnNZM2RuWjFwVVRVRTBSd3BCTVZWa1JIZEZRaTkzVVVWQmQwbElaMFJCVkVKblRsWklVMVZGUkVSQlMwSm5aM0pDWjBWR1FsRmpSRUY2UVdaQ1owNVdTRk5OUlVkRVFWZG5RbFJtQ2pBcmJsQldhVkZTYkhadGJ6SlBhMjlXWVV4SFRHaG9hMUI2UTBKblVWbEVWbEl3VWtGUlNDOUNTR04zWkZsYWVtRklVakJqU0UwMlRIazVibUZZVW04S1pGZEpkVmt5T1hSTU1ERnNaRWRHVGxsWVRuSk1NakZzWkVkR2RGbFlUbkpNVnpGMldXMXNjMXBUT0hWYU1td3dZVWhXYVV3elpIWmpiWFJ0WWtjNU13cGplVGxzV1ZoTmRHUllRbXRaV0ZKc1RGaENjMWxZVW0xaU0wcDBURzVzZEdKRlFubGFWMXA2VERKb2JGbFhVbnBNTTBwc1lrZFdhR015VlhaUFF6UjVDazVETkhsTVZ6a3dXVlJCTlVKbmIzSkNaMFZGUVZsUEwwMUJSVUpDUTNSdlpFaFNkMk42YjNaTU0xSjJZVEpXZFV4dFJtcGtSMngyWW01TmRWb3liREFLWVVoV2FXUllUbXhqYlU1MlltNVNiR0p1VVhWWk1qbDBUVUk0UjBOcGMwZEJVVkZDWnpjNGQwRlJTVVZGV0dSMlkyMTBiV0pIT1ROWU1sSndZek5DYUFwa1IwNXZUVVJaUjBOcGMwZEJVVkZDWnpjNGQwRlJUVVZMUkdONlRXcEtiVTU2VVROT1YwMTVUMFJyTTAxdFRURk5NbEpzV2tSb2FFNVVSVFZOVkZWNkNrMHlSVEpOVkZac1dWUkpNazFIVVhkSmQxbExTM2RaUWtKQlIwUjJla0ZDUWtGUlZsVnVWblZrTWtZMVNVVTVWVkZUUWxGamJUbHJaRmRPTUdGWE9YVUtUVU5aUjBOcGMwZEJVVkZDWnpjNGQwRlJWVVZIUlRGc1pFZEdUbGxZVG5KTU1qRnNaRWRHZEZsWVRuSk1WekYyV1cxc2MxcFVRWEpDWjI5eVFtZEZSUXBCV1U4dlRVRkZSMEpDTVhsYVYxcDZUREpvYkZsWFVucE1NMHBzWWtkV2FHTXlWWFpQUXpSNVRrTTBlVXhYT1RCWlZFRTNRbWR2Y2tKblJVVkJXVTh2Q2sxQlJVbENRekJOU3pKb01HUklRbnBQYVRoMlpFYzVjbHBYTkhWWlYwNHdZVmM1ZFdONU5XNWhXRkp2WkZkS01XTXlWbmxaTWpsMVpFZFdkV1JETldvS1lqSXdkMmRaVFVkRGFYTkhRVkZSUW1jM09IZEJVV3RGWkZGNGVtRklVakJqU0UwMlRIazVibUZZVW05a1YwbDFXVEk1ZEV3d01XeGtSMFpPV1ZoT2NncE1NakZzWkVkR2RGbFlUbkpNVnpGMldXMXNjMXBUT0hWYU1td3dZVWhXYVV3elpIWmpiWFJ0WWtjNU0yTjVPV3haV0UxMFpGaENhMWxZVW14TVdFSnpDbGxZVW0xaU0wcDBURzVzZEdKRlFubGFWMXA2VERKb2JGbFhVbnBNTTBwc1lrZFdhR015VlhaUFF6UjVUa00wZVV4WE9UQlpWRUUwUW1kdmNrSm5SVVVLUVZsUEwwMUJSVXRDUTI5TlMwUmplazFxU20xT2VsRXpUbGROZVU5RWF6Tk5iVTB4VFRKU2JGcEVhR2hPVkVVMVRWUlZlazB5UlRKTlZGWnNXVlJKTWdwTlIxRjNSM2RaUzB0M1dVSkNRVWRFZG5wQlFrTjNVVTVFUVhSNldsZDRiVXhYYUhaak0xSnNXa1JCTjBKbmIzSkNaMFZGUVZsUEwwMUJSVTFDUXpCTkNrc3lhREJrU0VKNlQyazRkbG95YkRCaFNGWnBURzFPZG1KVE9VNWFXRkpvVkZkR2VtRjVPWFJhV0ZKb1lsZEdlbUY1TVhSaU1rcHdZa2RWZDA5QldVc0tTM2RaUWtKQlIwUjJla0ZDUkZGUmNVUkRaek5OZWtsNVdtcGpNRTU2Vm1wTmFtYzFUbnBLYWs1VVRtdGFWMUUwV1ZSVmVFOVVSVEZOZWs1b1RtcEZNUXBhVjBWNVRtcENhMDFETUVkRGFYTkhRVkZSUW1jM09IZEJVVFJGU0hkM1pHTnRWbTFqZVRsdldsZEdhMk41T1hsYVYzaHNXVmhPYkV4NlozVk5hbEYxQ2sxcE1YWmtSMFYzUjFGWlMwdDNXVUpDUVVkRWRucEJRa1IzVVV4RVFXdDRUa1JGTUUxcVl6QlBSRlYzUzNkWlMwdDNXVUpDUVVkRWRucEJRa1ZCVVdRS1JFSjBiMlJJVW5kamVtOTJUREprY0dSSGFERlphVFZxWWpJd2RsUlhWakJaVlRGb1l6SnpkMGRCV1V0TGQxbENRa0ZIUkhaNlFVSkZVVkZMUkVGbmVBcE5WR013VGtSVk5FNXFRMEpvVVZsTFMzZFpRa0pCUjBSMmVrRkNSV2RTTTBSSVZtOWtTRkozWTNwdmRrd3laSEJrUjJneFdXazFhbUl5TUhaVVYxWXdDbGxWTVdoak1uTjJZbGRXTUZsWE1XaGpNbk4wWWxjNWFXRlhlR3hNZVRWdVlWaFNiMlJYU1haa01qbDVZVEphYzJJelpIcE1NMG94WW01a2FHVlRNWFlLWkVkRmRHTklTblphU0ZacVpFZHNkbUpwTlRWaVYzaEJZMjFXYldONU9XOWFWMFpyWTNrNWVWcFhlR3haV0U1c1RIcG5kVTFxVVhWTmFURjJaRWRGZHdwUFFWbExTM2RaUWtKQlIwUjJla0ZDUlhkUmNVUkRaek5OZWtsNVdtcGpNRTU2Vm1wTmFtYzFUbnBLYWs1VVRtdGFWMUUwV1ZSVmVFOVVSVEZOZWs1b0NrNXFSVEZhVjBWNVRtcENhMDFEUlVkRGFYTkhRVkZSUW1jM09IZEJVbEZGUlhkM1VtUXlPWGxoTWxwellqTmtabHBIYkhwalIwWXdXVEpuZDFoM1dVc0tTM2RaUWtKQlIwUjJla0ZDUmxGU1VrUkZPVzlrU0ZKM1kzcHZka3d5WkhCa1IyZ3hXV2sxYW1JeU1IWlVWMVl3V1ZVeGFHTXljM1ppVjFZd1dWY3hhQXBqTW5OMFlsYzVhV0ZYZUd4TU1rWnFaRWRzZG1KdVRYWmpibFoxWTNrNE1VMVVaelJQVkUxM1RVUk5lRTVUT1doa1NGSnNZbGhDTUdONU9EQk5RbGxIQ2tOcGMwZEJVVkZDWnpjNGQwRlNXVVZEUVhkSFkwaFdhV0pIYkdwTlEwRkhRMmx6UjBGUlVVSm5OemgzUVZKalJVVm5kMUZaYmxad1lrZFJkR05JU25ZS1draFdhbVJIYkhaaWFrSkxRbWR2Y2tKblJVVkJXVTh2VFVGRldVSkVkMDFQYmtwc1kwYzRObFJYVmpCWlZURm9Zekp6ZG1KWFZqQlpWekZvWXpKemRBcGlWemxwWVZkNGJFOXRWblZrYld4NVlqSTFkRnBYTlRCUGJVb3hZVmQ0YTB4WVFubGlNbEl4V1ROU2NHSXlOSGRuV1c5SFEybHpSMEZSVVVJeGJtdERDa0pCU1VWbVFWSTJRVWhuUVdSblJHUlFWRUp4ZUhOalVrMXRUVnBJYUhsYVducGpRMjlyY0dWMVRqUTRjbVlyU0dsdVMwRk1lVzUxYW1kQlFVRmhTM2NLYUhac1EwRkJRVVZCZDBKSVRVVlZRMGxSUTFBd1JYVm1NRFJyTTFNelJEZFZMMUYwWmpsTU4wTklSVlJPTUN0Ull6RkhRVXhQTVRFeGJYQnRlbmRKWndwRFlXSk5SREJsVDJReFNrNWFUWEEzYVM4ck9XVXpTVWxYTm5WRVp6aEViVGhQVEdoM1kxZGtkM013ZDBObldVbExiMXBKZW1vd1JVRjNUVVJoUVVGM0NscFJTWGhCVDBaUmNFWmFjbTlFVmpSU1ozazRhMEphVlZKWFVWaE1aV05xVmtzd04xTkJSVmhHVldJeldrOVFkV2hxV1ROVWFFRnRaR0ZtUVZoNmVVb0tSMUJxVHl0M1NYZEtRMmxvYlUxSWJHWjZjR0ZJVEcxbVJtdzRORTQxUm5GUlNIcFpTRkJHWldaS1NFazBSR05uYkdSbVVtOXpUMFJsZDJKa2RtTnhVUXBYTmxOV1NEQkpXZ290TFMwdExVVk9SQ0JEUlZKVVNVWkpRMEZVUlMwdExTMHRDZz09In1dfX0="
      }
    ],
    "timestampVerificationData": {
    },
    "certificate": {
      "rawBytes": "MIIHsjCCBzigAwIBAgIUYZ5vuKErozgRj8UrJrul9ibqTo8wCgYIKoZIzj0EAwMwNzEVMBMGA1UEChMMc2lnc3RvcmUuZGV2MR4wHAYDVQQDExVzaWdzdG9yZS1pbnRlcm1lZGlhdGUwHhcNMjYxMjI2MDQwNjA1WhcNMjYxMjI2MDQxNjA1WjAAMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAE1U3+ARSSSBt2xjrQ+de4Yg2CltQWr+J8J9Tw+ptN+1ka7jy2IVuN7qCE2fMQrxCv/ZOFztPhu5+bQoyvFdJcbKOCBlcwggZTMA4GA1UdDwEB/wQEAwIHgDATBgNVHSUEDDAKBggrBgEFBQcDAzAfBgNVHSMEGDAWgBTf0+nPViQRlvmo2OkoVaLGLhhkPzCBgQYDVR0RAQH/BHcwdYZzaHR0cHM6Ly9naXRodWIuY29tL01ldGFNYXNrL21ldGFtYXNrLW1vYmlsZS8uZ2l0aHViL3dvcmtmbG93cy9lYXMtdXBkYXRlLXBsYXRmb3JtLnltbEByZWZzL2hlYWRzL3JlbGVhc2UvOC4yNC4yLW90YTA5BgorBgEEAYO/MAEBBCtodHRwczovL3Rva2VuLmFjdGlvbnMuZ2l0aHVidXNlcmNvbnRlbnQuY29tMB8GCisGAQQBg78wAQIEEXdvcmtmbG93X2Rpc3BhdGNoMDYGCisGAQQBg78wAQMEKDczMjJmNzQ3NWMyODk3MmM1M2RlZDhhNTE5MTUzM2E2MTVlYTI2MGQwIwYKKwYBBAGDvzABBAQVUnVud2F5IE9UQSBQcm9kdWN0aW9uMCYGCisGAQQBg78wAQUEGE1ldGFNYXNrL21ldGFtYXNrLW1vYmlsZTArBgorBgEEAYO/MAEGBB1yZWZzL2hlYWRzL3JlbGVhc2UvOC4yNC4yLW90YTA7BgorBgEEAYO/MAEIBC0MK2h0dHBzOi8vdG9rZW4uYWN0aW9ucy5naXRodWJ1c2VyY29udGVudC5jb20wgYMGCisGAQQBg78wAQkEdQxzaHR0cHM6Ly9naXRodWIuY29tL01ldGFNYXNrL21ldGFtYXNrLW1vYmlsZS8uZ2l0aHViL3dvcmtmbG93cy9lYXMtdXBkYXRlLXBsYXRmb3JtLnltbEByZWZzL2hlYWRzL3JlbGVhc2UvOC4yNC4yLW90YTA4BgorBgEEAYO/MAEKBCoMKDczMjJmNzQ3NWMyODk3MmM1M2RlZDhhNTE5MTUzM2E2MTVlYTI2MGQwGwYKKwYBBAGDvzABCwQNDAtzZWxmLWhvc3RlZDA7BgorBgEEAYO/MAEMBC0MK2h0dHBzOi8vZ2l0aHViLmNvbS9NZXRhTWFzay9tZXRhbWFzay1tb2JpbGUwOAYKKwYBBAGDvzABDQQqDCg3MzIyZjc0NzVjMjg5NzJjNTNkZWQ4YTUxOTE1MzNhNjE1ZWEyNjBkMC0GCisGAQQBg78wAQ4EHwwdcmVmcy9oZWFkcy9yZWxlYXNlLzguMjQuMi1vdGEwGQYKKwYBBAGDvzABDwQLDAkxNDE0Mjc0ODUwKwYKKwYBBAGDvzABEAQdDBtodHRwczovL2dpdGh1Yi5jb20vTWV0YU1hc2swGAYKKwYBBAGDvzABEQQKDAgxMTc0NDU4NjCBhQYKKwYBBAGDvzABEgR3DHVodHRwczovL2dpdGh1Yi5jb20vTWV0YU1hc2svbWV0YW1hc2stbW9iaWxlLy5naXRodWIvd29ya2Zsb3dzL3J1bndheS1vdGEtcHJvZHVjdGlvbi55bWxAcmVmcy9oZWFkcy9yZWxlYXNlLzguMjQuMi1vdGEwOAYKKwYBBAGDvzABEwQqDCg3MzIyZjc0NzVjMjg5NzJjNTNkZWQ4YTUxOTE1MzNhNjE1ZWEyNjBkMCEGCisGAQQBg78wARQEEwwRd29ya2Zsb3dfZGlzcGF0Y2gwXwYKKwYBBAGDvzABFQRRDE9odHRwczovL2dpdGh1Yi5jb20vTWV0YU1hc2svbWV0YW1hc2stbW9iaWxlL2FjdGlvbnMvcnVucy81MTg4OTMwMDMxNS9hdHRlbXB0cy80MBYGCisGAQQBg78wARYECAwGcHVibGljMCAGCisGAQQBg78wARcEEgwQYnVpbGQtcHJvZHVjdGlvbjBKBgorBgEEAYO/MAEYBDwMOnJlcG86TWV0YU1hc2svbWV0YW1hc2stbW9iaWxlOmVudmlyb25tZW50OmJ1aWxkLXByb2R1Y3Rpb24wgYoGCisGAQQB1nkCBAIEfAR6AHgAdgDdPTBqxscRMmMZHhyZZzcCokpeuN48rf+HinKALynujgAAAaKwhvlCAAAEAwBHMEUCIQCP0Euf04k3S3D7U/Qtf9L7CHETN0+Qc1GALO111mpmzwIgCabMD0eOd1JNZMp7i/+9e3IIW6uDg8Dm8OLhwcWdws0wCgYIKoZIzj0EAwMDaAAwZQIxAOFQpFZroDV4Rgy8kBZURWQXLecjVK07SAEXFUb3ZOPuhjY3ThAmdafAXzyJGPjO+wIwJCihmMHlfzpaHLmfFl84N5FqQHzYHPFefJHI4DcgldfRosODewbdvcqQW6SVH0IZ"
    }
  },
  "dsseEnvelope": {
    "payload": "eyJfdHlwZSI6Imh0dHBzOi8vaW4tdG90by5pby9TdGF0ZW1lbnQvdjEiLCJzdWJqZWN0IjpbeyJuYW1lIjoiaW5kZXgtZGMwNmVmMjI0NDczMmE4N2MyNDdjNTlmYmQyYzU5ZTYuaGJjIiwiZGlnZXN0Ijp7InNoYTI1NiI6ImNhZjU1MjliNzNjMWMxZTQ4ZWNjMTA3OGJiZjRmMDE1YmMxMjU0NzJiNzBiMTQ3MWNiYTgyMTIwMDllMGIxMTMifX1dLCJwcmVkaWNhdGVUeXBlIjoiaHR0cHM6Ly9naXRodWIuY29tL01ldGFNYXNrL21ldGFtYXNrLW1vYmlsZS9hdHRlc3RhdGlvbnMvZWFzLXVwZGF0ZS92MSIsInByZWRpY2F0ZSI6eyJjaGFubmVsIjoicHJvZHVjdGlvbiIsImJyYW5jaCI6InByb2R1Y3Rpb24iLCJwbGF0Zm9ybSI6ImFuZHJvaWQiLCJ1cGRhdGVJZCI6IjAxYTJiMDg2LWUxMGItNzIzMi1iYmZjLWVhMjg1ZmY0YTk4MCIsInVwZGF0ZUdyb3VwSWQiOiJkZTIyMzBlNS1kYTAyLTQxZGQtYTFkMy02N2Q4YzlhNDcyOGYiLCJydW50aW1lVmVyc2lvbiI6IjguMjQuMCIsImNvbW1pdCI6IjczMjJmNzQ3NWMyODk3MmM1M2RlZDhhNTE5MTUzM2E2MTVlYTI2MGQifX0=",
    "payloadType": "application/vnd.in-toto+json",
    "signatures": [
      {
        "sig": "MEYCIQCErp4Eo/G0slb1z8s5l07a7GReRI+qmTwHIaqTQa254AIhAImWMOe+pFdbBkiHheuSEwrAlXYefwkrsDEL07cDTAeD"
      }
    ]
  }
}

<?xml version="1.0" encoding="utf-8"?>
<resources>

    <!-- Brazil -->
    <ontimcarrier carrier="retbr_retbr"        elabelpath="/system/etc/regulatory/regulatory_info_xt2053-5_br.png" />
    <ontimcarrier carrier="amxbr_clarobr"      elabelpath="/system/etc/regulatory/regulatory_info_xt2053-5_br.png" />
    <ontimcarrier carrier="timbr_timbr"        labelpath=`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"/system/etc/regulatory/regulatory_info_xt2053-5_br.png" />

</resources>


##### https://auth.cern.ch/auth/realms/cern/protocol/openid-connect/auth?client_id=application-portal&redirect_uri=https%3A%2F%2Fapplication-portal.web.cern.ch%2F&state=7aebecd2-57da-41b3-90c6-0575c8c29e06&response_mode=fragment&response_type=id_token%20token&scope=openid&nonce=6fdadf85-7dbf-413d-81d5-fab0d10505e8&code_challenge=zB4FGwkIdDz4BNY9lyFvX18ab0n2N68jZ6E9zNCXxE4&code_challenge_method=S256


diff --git a/fbb.txt b/fbb.txt
new file mode 100644
index 0000000..f4ecdbe
--- /dev/null
+++ b/fbb.txt
@@ -0,0 +1 @@
+adding a new feature
# Reference: #7028.
# Documentation for feature-specific page for security overview at enterprise-level.
versions:
  fpt: '*722960102320066137'
  ghec: '*'
  ghes: '>= 3.7'
  ghae: '>= 3.7'
  

## Hi there 👋

<!--

**Here are some ideas to get you started:**

🙋‍♀️ A short introduction - what is your organization all about?
🌈 Contribution guidelines - how can the community get involved?
👩‍💻 Useful resources - where can the community find your docs? Is there anything else the community should know?
🍿 Fun facts - what does your team eat for breakfast?
🧙 Remember, you can do mighty things with the power of [Markdown](https://docs.github.com/github/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
-->

@Edgarruiz8585


### {traducir=traslado}

diff --git a/_posts/2022-02-01-newsletter.md b/_posts/2022-02-01-newsletter.md
new file mode 100644
index 0000000..ee4d308
--- /dev/null
+++ b/_posts/2022-02-01-newsletter.md
@@ -0,0 +1,24 @@
+---
+title: Samsung Internet Newsletter February 2022
+---
+
+This past month we have been....
+
+<!--more-->
+

```
curl -fsO "https://nodejs.org/dist/${VERSION}/SHASUMS256.txt.asc" \
&& gpgv --keyring="/path/to/nodejs-keyring.kbx" --output SHASUMS256.txt < SHASUMS256.txt.asc \
&& shasum --check SHASUMS256.txt
+Enjoy this ghc c2e04040b807a8530e5c83de56bdaaf63a0f183f8fd449bbe6e41f660e647427 *composer.phar
```
:
+
+## [Samsung Internet | Samsung Developers](https://developer.samsung.com/internet)
+
+Insert your descriptive text here...
+* Why is this exciting or relevant?
+* You can use markdown
+
+— Your name: Edgar Manuel Ruiz Arias 
+ -apodo: Edgarruiz8585 
+<figure><img src="https://d3unf4s5rp9dfh.cloudfront.net/SDP/SNS_1280x630.jpg" alt="">
+<figcaption>Demos, articles and documentation to help you make the most of the latest web features in Samsung Internet.</figcaption>
+</figure>
+-https://paypal.me/edgarin8524jj?locale.x=es_XC&country.x=MX
+-https://www.samsung.com/mx/
+<!-- paste posts here -->
diff --git a/assets/css/style.scss b/assets/css/style.scss
index cb83d4d..0ff37fd 100644
--- a/assets/css/style.scss
+++ b/assets/css/style.scss
@@ -7,3 +7,10 @@ figure>img {
 	max-height: 30vh;
 	width: auto;
 }
+
+iframe[seamless]{
+    background-color: transparent;
+    border: 0px none transparent;
+    padding: 0px;
+    overflow: hidden;
+}
diff --git a/index.md b/index.md
index 0fd6bd9..d0bc01d 100644
--- a/index.md
+++ b/index.md
@@ -2,10 +2,9 @@
 title: Samsung Internet Newsletter Archive
 ---
 
-There has been {{site.posts.size}} newsletters made. 
-{% for post in site.posts %}
+<iframe frameborder="0" allowtransparency="true" scrolling="no" seamless="seamless" style="width:100%;" src="https://samsung.us11.list-manage.com/subscribe?u=498f4566539b5e6a3e0505d7d&id=d4fc769788"></iframe>
 
-## [{{ post.title }}]({{ post.url | relative_url }})
+There has been {{site.posts.size}} newsletters made. 
+{% for post in site.posts %}## [{{ post.title }}]({{ post.url | relative_url }})
 {{ post.excerpt }}
-
 {% endfor %}
Reference Manual
Here is a list of all related documentation pages:

Package Alignment/CommonAlignment
Package Alignment/LaserAlignment
Package Alignment/LaserAlignmentSimulation
Package Alignment/LaserDQM
Package Alignment/MillePedeAlignmentAlgorithm
Package Alignment/TrackerAlignment
Package CalibCalorimetry/HcalAlgos
Package CalibCalorimetry/HcalPlugins
Package CalibFormats/HcalObjects
Package CalibFormats/SiStripObjects
Package CalibMuon/DTCalibration
Package CalibTracker/SiPixelConnectivity
Package CondCore/DBCommon
Package CondCore/DBOutputService
Package CondCore/ESSources
Package CondCore/IOVService
Package CondCore/MetaDataService
Package CondCore/Modules
Package CondCore/PluginSystem
Package CondCore/TagCollection
Package CondCore/Utilities
Package CondFormats/HcalObjects
Package CondFormats/SiPixelObjects
Package CondFormats/SiStripObjects
Package Configuration/EventContent
Package Configuration/StandardSequences
Package Configuration/StandardSequences - more details
Package DataFormats/Alignment
Package DataFormats/BTauReco
Package DataFormats/CaloTowers
Package DataFormats/Candidate
Package DataFormats/Common
Package DataFormats/Common: container classes
Package DataFormats/Common: EDM classes
Package DataFormats/Common: helper classes
Package DataFormats/Common: reference classes
Package DataFormats/CSCDigi
Package DataFormats/CSCRecHit
Package DataFormats/DTDigi
Package DataFormats/DTRecHit
Package DataFormats/EgammaCandidates
Package DataFormats/EgammaReco
Package DataFormats/FEDRawData
Package DataFormats/HcalDetId
Package DataFormats/HcalDigi
Package DataFormats/HcalRecHit
Package DataFormats/HepMCCandidate
Package DataFormats/HLTReco
Package DataFormats/JetReco
Package DataFormats/L1GlobalTrigger
Package DataFormats/L1Trigger
Package DataFormats/Math
Package DataFormats/METReco
Package DataFormats/MuonData
Package DataFormats/MuonDetId
Package DataFormats/MuonReco
Package DataFormats/ParticleFlowReco
Package DataFormats/PatCandidates
Package DataFormats/RecoCandidate
Package DataFormats/RPCDigi
Package DataFormats/RPCRecHit
Package DataFormats/SiPixelCluster
Package DataFormats/SiPixelDetId
Package DataFormats/SiStripDetId
Package DataFormats/SiStripDigi
Package DataFormats/TrackerRecHit2D
Package DataFormats/TrackingRecHit
Package DataFormats/TrackReco
Package DataFormats/VertexReco
AOD data tier
Calorimetry Packages
Common Data Formats Packages
Conditions data
Framework and Event Data Model Packages
Geometry
Magnetic Field related Packages
Muon Packages
RAW data tier
RAW Data Format Packages
RECO data tier
Reconstruction Packages
RECO and AOD Data Format Packages
The Reference Manual
Building and configuring the Reference Manual
Common services
SIM data tier
SIM Data Format Packages
Simulation Packages
Tracker Packages
Analysis Tools Release Notes - CMSSW_2_1_x
Calibration and Alignment Release Notes - CMSSW_2_1_x
DQM Release Notes - CMSSW_2_1_x
Fast Simulation Release Notes - CMSSW_2_1_x
Framework Release Notes - CMSSW_2_1_X
HLT Release Notes - CMSSW_2_1_x
L1 Software Release Notes - CMSSW_2_1_x
Reconstruction Release Notes - CMSSW_2_1_x
Package Documentation/ReleaseNotes
Release Notes for CMSSW_2_1_x
Simulation Release Notes - CMSSW_2_1_x
Visualization Release Notes - CMSSW_2_1_x
Package DQM/EcalBarrelMonitorClient
Package DQM/EcalBarrelMonitorDbModule
Package DQM/EcalBarrelMonitorModule
Package DQM/EcalBarrelMonitorTasks
Package DQM/EcalCommon
Package DQM/EcalEndcapMonitorClient
Package DQM/EcalEndcapMonitorDbModule
Package DQM/EcalEndcapMonitorModule
Package DQM/EcalEndcapMonitorTasks
Package DQM/HcalMonitorClient
Package DQM/HcalMonitorModule
Package DQM/HcalMonitorTasks
Package DQM/SiPixelMonitorDigi
Package DQM/SiPixelMonitorRawData
Package Validation/TrackerRecHits
Package DQM/SiStripCommissioningSources
Package DQM/SiStripCommon
Package EventFilter/AutoBU
Package EventFilter/CastorRawToDigi
Package EventFilter/CSCRawToDigi
Package EventFilter/DTRawToDigi
Package EventFilter/DTTFRawToDigi
Package EventFilter/HcalRawToDigi
Package EventFilter/L1GlobalTriggerRawToDigi
Package EventFilter/Modules
Package EventFilter/Processor
Package EventFilter/ResourceBroker
Package EventFilter/ShmBuffer
Package EventFilter/ShmReader
Package EventFilter/SiPixelRawToDigi
Package EventFilter/SiStripRawToDigi
Package EventFilter/StorageManager
Package EventFilter/Utilities
Package FastSimulation/PileUpProducer
Package FWCore/Framework
Package FWCore/FWLite
Package FWCore/Integration
Package FWCore/MessageLogger
Package FWCore/MessageService
Package FWCore/Modules
Package FWCore/ParameterSet
Package FWCore/Python
Package FWCore/ServiceRegistry
Package FWCore/Services
Package FWCore/Skeletons
Package FWCore/Utilities
Package Geometry/CaloGeometry
Package Geometry/CaloTopology
Package Geometry/CommonDetUnit
Package Geometry/CommonTopologies
Package Geometry/DTGeometry
Package Geometry/DTGeometryBuilder
Package Geometry/GlobalTrackingGeometryBuilder
Package Geometry/MuonNumbering
Package Geometry/TrackerCommonData
Package Geometry/TrackerGeometryBuilder
Package Geometry/TrackerNumberingBuilder
Package HLTrigger/Configuration
Package IORawData/DTCommissioning
Package IORawData/HcalTBInputService
Package L1Trigger/CSCTriggerPrimitives
Package L1Trigger/DTBti
Package L1Trigger/DTSectorCollector
Package L1Trigger/DTTrackFinder
Package L1Trigger/DTTraco
Package L1Trigger/DTTrigger
Package L1Trigger/DTTriggerServerPhi
Package L1Trigger/DTTriggerServerTheta
Package L1Trigger/DTUtilities
Package L1Trigger/GlobalCaloTrigger
Package L1Trigger/GlobalMuonTrigger
Package L1Trigger/GlobalTrigger
Package L1Trigger/GlobalTriggerAnalyzer
Package L1Trigger/L1ExtraFromDigis
Package L1TriggerOffline/L1ExtraTestAnalyzer
Package L1Trigger/TextToDigi
Package L1TriggerConfig/DTTrackFinder
Package L1TriggerConfig/L1GeometryProducers
Package L1TriggerConfig/L1ScalesProducers
Package MagneticField/Engine
Package MagneticField/UniformEngine
Package MagneticField/VolumeBasedEngine
Package OnlineDB/SiStripConfigDb
Package OnlineDB/SiStripESSources
Package PerfTools/Callgrind
Package PerfTools/EdmEvent
Package PhysicsTools/CandUtils
Physics Analysis Tools Packages
Package PhysicsTools/HepMCCandAlgos
Package PhysicsTools/JetMCAlgos
Package PhysicsTools/JetMCUtils
Package PhysicsTools/CandExample
Package PhysicsTools/PythonAnalysis
Package PhysicsTools/RecoAlgos
Package PhysicsTools/UtilAlgos
Package PhysicsTools/Utilities
Package RecoBTag/BTagTools
Package RecoBTag/Configuration
Package RecoBTag/SoftLepton
Package RecoBTag/TrackProbability
Package RecoEcal/EgammaCoreTools
Package RecoJets/JetAlgorithms
Package RecoJets/JetAnalyzers
Package RecoLocalCalo/CaloTowersCreator
Package RecoLocalCalo/Configuration/ecalLocalReco
Package RecoLocalCalo/HcalRecAlgos
Package RecoLocalCalo/HcalRecProducers
Package RecoLocalMuon/Configuration
Package RecoLocalMuon/CSCSegment
Package RecoLocalMuon/DTRecHit
Package RecoLocalMuon/DTSegment
Package RecoLocalTracker/ClusterParameterEstimator
Package RecoLocalTracker/Configuration
Package RecoLocalTracker/SiPixelClusterizer
Package RecoLocalTracker/SiPixelRecHits
Package RecoLocalTracker/SiStripRecHitConverter
Package RecoLocalTracker/SiStripZeroSuppression
Package RecoMuon/Configuration
Package RecoMuon/CosmicMuonProducer
Package RecoMuon/GlobalMuonProducer
Package RecoMuon/GlobalTrackFinder
Package RecoMuon/L2MuonIsolationProducer
Package RecoMuon/L3MuonIsolationProducer
Package RecoMuon/L3MuonProducer
Package RecoMuon/MuonIsolation
Package RecoMuon/MuonIsolationProducers
Package RecoMuon/TrackerSeedGenerator
Package RecoParticleFlow/PFClusterProducer
Package RecoParticleFlow/PFClusterTools
Package RecoParticleFlow/PFProducer
Package RecoParticleFlow/PFRootEvent
Package RecoTBCalo/HcalTBObjectUnpacker/
Package RecoTBCalo/HcalTBTools
Package RecoTracker/TkHitPairs
Package RecoTracker/TkMSParametrization
Package RecoTracker/TkSeedGenerator
Package RecoTracker/TkTrackingRegions
Package RecoTracker/TrackProducer
Package RecoVertex/TertiaryTracksVertexFinder
Package SUBSYSTEM/PACKAGE
Package SimCalorimetry/EcalElectronicsEmulation
Package SimCalorimetry/EcalSimAlgos
Package SimCalorimetry/EcalSimProducers
Package SimCalorimetry/EcalZeroSuppressionAlgos
Package SimCalorimetry/EcalZeroSuppressionProducers
Package SimDataFormats/CaloHit
Package SimDataFormats/TrackerDigiSimLink
Package SimDataFormats/TrackingAnalysis
Package SimG4CMS/EcalTestBeam
Package SimG4CMS/Tracker
Package SimGeneral/HepPDTESSource
Package SimGeneral/HepPDTRecord
Package SimGeneral/TrackingAnalysis
Package SimMuon/CSCDigitizer
Package SimTracker/Common
Package SimTracker/Records
Package SimTracker/SiPixelDigitizer
Package SimTracker/SiStripDigitizer
Package SimTracker/TrackAssociation
Package SimTracker/TrackAssociatorESProducer
Package SimTracker/TrackerHitAssociation
Package SimTracker/VertexAssociation
Package TBDataFormats/HcalTBObjects
Package TrackingTools/KalmanUpdators
Package TrackingTools/MaterialEffects
Package TrackingTools/TrackFitters
Package TrackPropagation/SteppingHelixPropagator
Package Validation/EcalClusters
Package Validation/EcalDigis
Package Validation/GlobalDigis
Package Validation/GlobalHits
Package Validation/GlobalRecHits
Package Validation/RecoEgamma
Package Validation/RecoTrack
Package Validation/TrackerDigis

##### https://cms-ecaldaq-doxygen.web.cern.ch/cms-ecaldaq-doxygen/
