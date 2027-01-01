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
<tr><td><div id="tag3558" onclick="CopyToClipboard('tag3558');return false;" class="tag-decoration">alpinevpn</div><div id="tag27549" onclick="CopyToClipboard('tag27549');return false;" class="tag-decoration">alpinevpn-908fb2f</div></td><td>Alpine 3.25</td><td><a href="https://github.com/hotio/base/commit/908fb2fd14dfae09d8f3c7906e8ad83c7f0097de" target="_blank">try all found PIA servers, see pull request #32 and #33</a></td><td><a href="https://github.com/hotio/base/actions/runs/53093158409" target="_blank">2027-01-01 05:14:39</a></td></tr>
<tr><td><div id="tag9858" onclick="CopyToClipboard('tag9858');return false;" class="tag-decoration">noblevpn</div><div id="tag18869" onclick="CopyToClipboard('tag18869');return false;" class="tag-decoration">noblevpn-ce89f1f</div></td><td>Ubuntu 24.04</td><td><a href="https://github.com/hotio/base/commit/ce89f1fdf08cb329be13604bcd41c0abc0d4c8f0" target="_blank">try all found PIA servers, see pull request #32 and #33</a></td><td><a href="https://github.com/hotio/base/actions/runs/53093236535" target="_blank">2027-01-01 05:15:15</a></td></tr>
<tr><td><div id="tag6281" onclick="CopyToClipboard('tag6281');return false;" class="tag-decoration">resolutevpn</div><div id="tag17068" onclick="CopyToClipboard('tag17068');return false;" class="tag-decoration">resolutevpn-65596a5</div></td><td>Ubuntu 26.04</td><td><a href="https://github.com/hotio/base/commit/65596a5f8a4104e269301f7e1f7f405cc108fd2f" target="_blank">try all found PIA servers, see pull request #32 and #33</a></td><td><a href="https://github.com/hotio/base/actions/runs/53093204272" target="_blank">2027-01-01 05:15:02</a></td></tr>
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
