---
hide:
  - toc
title: hotio/base
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/base){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/base){ class="header-links" target="_blank" rel="noopener" }  

<div id="tags-table">
  <table>
    <thead>
      <tr>
        <th>Tags <span class="twemoji" title="Click Tag to Copy"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M11 9h2V7h-2m1 13c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8m0-18A10 10 0 0 0 2 12a10 10 0 0 0 10 10 10 10 0 0 0 10-10A10 10 0 0 0 12 2m-1 15h2v-6h-2z"></path></svg></span></th>
        <th>Description</th>
        <th>Commit</th>
        <th>Last Updated</th>
      </tr>
    </thead>
    <tbody id="tags-table-body">
<tr><td><div id="tag2490" onclick="CopyToClipboard('tag2490');return false;" class="tag-decoration">alpinevpn</div><div id="tag1796" onclick="CopyToClipboard('tag1796');return false;" class="tag-decoration">alpinevpn-3f0e906</div></td><td>Alpine 3.25</td><td><a href="https://github.com/hotio/base/commit/3f0e906ea806afabcdc05a246638ba4bf1729044" target="_blank">Update to Alpine 3.25</a></td><td><a href="https://github.com/hotio/base/actions/runs/51897677718" target="_blank">2026-12-26 04:36:51</a></td></tr>
<tr><td><div id="tag20194" onclick="CopyToClipboard('tag20194');return false;" class="tag-decoration">noblevpn</div><div id="tag2743" onclick="CopyToClipboard('tag2743');return false;" class="tag-decoration">noblevpn-c349643</div></td><td>Ubuntu 24.04</td><td><a href="https://github.com/hotio/base/commit/c3496438df29448150e6927e7fbf96504b367d5d" target="_blank">Modified: packages.txt</a></td><td><a href="https://github.com/hotio/base/actions/runs/52584822594" target="_blank">2026-12-29 18:22:25</a></td></tr>
<tr><td><div id="tag12721" onclick="CopyToClipboard('tag12721');return false;" class="tag-decoration">resolutevpn</div><div id="tag12170" onclick="CopyToClipboard('tag12170');return false;" class="tag-decoration">resolutevpn-004b455</div></td><td>Ubuntu 26.04</td><td><a href="https://github.com/hotio/base/commit/004b45511819d1871eea3447d67b147b62c924d4" target="_blank">Update to Ubuntu 26.04</a></td><td><a href="https://github.com/hotio/base/actions/runs/51899885579" target="_blank">2026-12-26 04:58:30</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="base" \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/base:alpinevpn
    ```

=== "compose"

    ```yaml linenums="1"
    services:
      base:
        container_name: base
        image: ghcr.io/hotio/base:alpinevpn
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
        volumes:
          - /<host_folder_config>:/config
    ```

This image is the base image for all other application images, however it can be used as a standalone VPN image for other images to attach to.

--8<-- "includes/wireguard.md"
