v1: https://lore.kernel.org/all/20261106-octeon-ethernet-cleanup-v1-1-c2097ddf0f1e@gmail.com/

Yes, I found it with... An LLM -_- , I don't know, it looked good for me (but nobody reply it luckily)

---
From: "Oscar Alejandro Sánchez Lucero" <aleszlucero@gmail.com>
To: Greg Kroah-Hartman <gregkh@linuxfoundation.org>
Cc: linux-staging@lists.linux.dev, linux-kernel@vger.kernel.org,
	"Oscar Alejandro Sánchez Lucero" <aleszlucero@gmail.com>
Subject: [PATCH] staging: octeon: remove unnecessary parentheses
Date: Fri, 06 Nov 2026 22:59:03 -0600	[thread overview]
Message-ID: <20261106-octeon-ethernet-cleanup-v1-1-c2097ddf0f1e@gmail.com> (raw)

Remove unnecessary parentheses around conditional expressions in
ethernet.c to satisfy checkpatch.pl --strict warnings.

Signed-off-by: Oscar Alejandro Sánchez Lucero <aleszlucero@gmail.com>
---
 drivers/staging/octeon/ethernet.c | 18 +++++++++---------
 1 file changed, 9 insertions(+), 9 deletions(-)

diff --git a/drivers/staging/octeon/ethernet.c b/drivers/staging/octeon/ethernet.c
index 42ec4b8324a8..f374fdf8f7a9 100644
--- a/drivers/staging/octeon/ethernet.c
+++ b/drivers/staging/octeon/ethernet.c
@@ -262,9 +262,9 @@ static int cvm_oct_common_change_mtu(struct net_device *dev, int new_mtu)
 
```diff
  dev->mtu = new_mtu;

-	if ((interface < 2) &&
-	    (cvmx_helper_interface_get_mode(interface) !=
-		CVMX_HELPER_INTERFACE_MODE_SPI)) {
+	if (interface < 2 &&
+	    cvmx_helper_interface_get_mode(interface) !=
+		CVMX_HELPER_INTERFACE_MODE_SPI) {
 		int index = INDEX(priv->port);
 		/* Add ethernet header and FCS, and VLAN if configured. */
 		int max_packet = new_mtu + mtu_overhead;
@@ -308,9 +308,9 @@ static void cvm_oct_common_set_multicast_list(struct net_device *dev)
 	struct octeon_ethernet *priv = netdev_priv(dev);
 	int interface = INTERFACE(priv->port);

-	if ((interface < 2) &&
-	    (cvmx_helper_interface_get_mode(interface) !=
-		CVMX_HELPER_INTERFACE_MODE_SPI)) {
+	if (interface < 2 &&
+	    cvmx_helper_interface_get_mode(interface) !=
+		CVMX_HELPER_INTERFACE_MODE_SPI) {
 		union cvmx_gmxx_rxx_adr_ctl control;
 		int index = INDEX(priv->port);
 
@@ -360,9 +360,9 @@ static int cvm_oct_set_mac_filter(struct net_device *dev)
 	union cvmx_gmxx_prtx_cfg gmx_cfg;
 	int interface = INTERFACE(priv->port);



-	if ((interface < 2) &&
-	    (cvmx_helper_interface_get_mode(interface) !=
-		CVMX_HELPER_INTERFACE_MODE_SPI)) {
+	if (interface < 2 &&
+	    cvmx_helper_interface_get_mode(interface) !=
+		CVMX_HELPER_INTERFACE_MODE_SPI) {
 		int i;
 		const u8 *ptr = dev->dev_addr;
 		u64 mac = 0;

---
base-commit: ddfe51b0a0f5dc9e415cc2c8ad8db17532dd426b
change-id: 20261106-octeon-ethernet-cleanup-83fc01c517f6
```

Best regards,

Oscar Alejandro Sánchez Lucero <aleszlucero@gmail.com>
****

---
I didn't know that Greg says this in the past, but is ok... https://lore.kernel.org/linux-staging/2026100127-fifty-wrought-2d30@gregkh/

---

From: Greg KH <gregkh@linuxfoundation.org>
To: Omer PALA <palaomer100@gmail.com>
Cc: sudipm.mukherjee@gmail.com, teddy.wang@siliconmotion.com,
	linux-fbdev@vger.kernel.org, linux-staging@lists.linux.dev,
	linux-kernel@vger.kernel.org
Subject: Re: [PATCH] staging: sm750fb: remove unnecessary parentheses
Date: Thu, 1 Oct 2026 07:48:22 +0200	[thread overview]
Message-ID: <2026100127-fifty-wrought-2d30@gregkh> (raw)
In-Reply-To: <20260916090145.34881-1-palaomer100@gmail.com>

On Wed, Sep 16, 2026 at 12:01:45PM +0300, Omer PALA wrote:
> Remove unnecessary parentheses around equality checks in sm750_accel.c
> 
> and ddk750_swi2c.c to clear checkpatch.pl checks and improve code
> 
> readability.

Why the extra blank lines in the changelog text?

And no, this doesn't increase readability, now you need to go and
remember the operator precidence ordering, right?  checkpatch shouldn't
be warning of this option in these files, are you sure you are using the
latest tree?

thanks,

greg k-h
