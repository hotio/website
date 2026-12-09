---
hide:
  - toc
title: hotio/sabnzbd
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/sabnzbd/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag30284" onclick="CopyToClipboard('tag30284');return false;" class="tag-decoration">nightly</div><div id="tag995" onclick="CopyToClipboard('tag995');return false;" class="tag-decoration">nightly-7aae639</div><div id="tag3461" onclick="CopyToClipboard('tag3461');return false;" class="tag-decoration">nightly-19cd194ce9ac7d929d0dbb0c054ca268a14c91ed</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/7aae639d79fb1d06c47421aa0f70d09543da6a97" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/48168792499" target="_blank">2026-12-08 21:45:29</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag19405" onclick="CopyToClipboard('tag19405');return false;" class="tag-decoration">release</div><div id="tag22649" onclick="CopyToClipboard('tag22649');return false;" class="tag-decoration">release-db3b1f9</div><div id="tag13315" onclick="CopyToClipboard('tag13315');return false;" class="tag-decoration">release-5.1.3</div><div id="tag5524" onclick="CopyToClipboard('tag5524');return false;" class="tag-decoration">release-v5</div><div id="tag16036" onclick="CopyToClipboard('tag16036');return false;" class="tag-decoration">release-v5.1</div><div id="tag23032" onclick="CopyToClipboard('tag23032');return false;" class="tag-decoration">release-v5.1.3</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/db3b1f9756ba22f2283942e5d193963c1a61781b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/47557513205" target="_blank">2026-12-05 19:05:10</a></td></tr>
<tr><td><div id="tag2929" onclick="CopyToClipboard('tag2929');return false;" class="tag-decoration">testing</div><div id="tag28511" onclick="CopyToClipboard('tag28511');return false;" class="tag-decoration">testing-742e3ea</div><div id="tag2917" onclick="CopyToClipboard('tag2917');return false;" class="tag-decoration">testing-5.2.0RC4</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/742e3eabf74addb875e8b5faec67106cc9e15040" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/48243793664" target="_blank">2026-12-09 06:26:42</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="sabnzbd" \
        -p 8080:8080 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e WEBUI_PORTS="8080/tcp" \ #(3)!
        -e ARGS="" \
        -e TZ="Etc/UTC" \
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/sabnzbd
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      sabnzbd:
        container_name: sabnzbd
        image: ghcr.io/hotio/sabnzbd
        ports:
          - "8080:8080"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8080/tcp #(3)!
          - ARGS
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
