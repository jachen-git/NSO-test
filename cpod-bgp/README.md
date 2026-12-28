# CPOD BGP service package

Draft template-only package for NSO 6.4 and `cisco-iosxr-cli-7.66`. It is based on the provided device configuration and XML export. It has not been built or tested against NSO or the NED. Do not deploy it to production before the checks below pass.

## Service structure

Create one `cpod-bgp-device` service per device. It owns the fixed neighbor group, policies, prefix sets and community sets. Its inputs are the device, remote AS, password, public prefixes, infrastructure prefixes, and the optional allow-all entry. Local AS is fixed at 64812. Prefix entries have a numeric ID, an IPv4 prefix, and optional `ge` and `le` lengths.

Create one `cpod-bgp-neighbor` service for each neighbor. It refers to the shared device service and specifies the neighbor address. Multiple neighbor services on the same device share all group settings. The device service cannot be deleted while a neighbor service refers to it.

The allow-all option defaults to false. It adds `0.0.0.0/0 le 32` to `IPV4-ALL-PFX`. It is not a security guard: users can enter other broad prefixes in either prefix list. Review all prefix inputs and the resulting route policy.

## Security and deployment checks

The service password leaf uses NSO's encrypted-string type. The template uses the NED's `clear` encoding, as shown in the supplied neighbor XML. The available XML does **not** establish the neighbor-group password leaf's YANG type, how NSO transfers the encrypted service value to that leaf, or whether the NED stores the resulting device configuration encrypted. It may expose plaintext in CDB, dry-runs, logs, backups or device output. Verify the NED schema, value conversion, access controls and storage with a disposable test password before using any real credential. Do not assume that device-side `clear` is encrypted.

These fixed group, policy and set names may already exist or be shared with other services. Review NSO service ownership and the complete dry-run before deployment, modification or deletion. The package does not enforce exclusive ownership against external configuration.

## Build and validate

On the NSO host, source its `ncsrc`, place this package under the NSO packages directory, and run `make` in `cpod-bgp/src`. Load the package and check the package reload result. Use a lab device or netsim with the specified NED, and verify create, update and delete dry-runs for the shared device service and two neighbors. Check prefix variants with neither modifier, each modifier separately, both modifiers, and allow-all on and off. Verify the password's actual treatment and the IOS XR output separately. Compare the dry-run to the intended configuration before any commit.
