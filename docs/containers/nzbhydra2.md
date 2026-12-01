---
hide:
  - toc
title: hotio/nzbhydra2
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/nzbhydra2){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/nzbhydra2){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/theotherp/nzbhydra2){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag18591" onclick="CopyToClipboard('tag18591');return false;" class="tag-decoration">release</div><div id="tag23364" onclick="CopyToClipboard('tag23364');return false;" class="tag-decoration">release-9896546</div><div id="tag22938" onclick="CopyToClipboard('tag22938');return false;" class="tag-decoration">release-9.3.4</div><div id="tag22217" onclick="CopyToClipboard('tag22217');return false;" class="tag-decoration">release-v9</div><div id="tag29409" onclick="CopyToClipboard('tag29409');return false;" class="tag-decoration">release-v9.3</div><div id="tag28740" onclick="CopyToClipboard('tag28740');return false;" class="tag-decoration">release-v9.3.4</div></td><td>Releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/989654691fdb8fd8c191f146a64992450a2a14a1" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/45814585581" target="_blank">2026-11-26 11:53:15</a></td></tr>
<tr><td><div id="tag15098" onclick="CopyToClipboard('tag15098');return false;" class="tag-decoration">testing</div><div id="tag17192" onclick="CopyToClipboard('tag17192');return false;" class="tag-decoration">testing-176baca</div><div id="tag23552" onclick="CopyToClipboard('tag23552');return false;" class="tag-decoration">testing-9.4.0</div><div id="tag660" onclick="CopyToClipboard('tag660');return false;" class="tag-decoration">testing-v9</div><div id="tag15331" onclick="CopyToClipboard('tag15331');return false;" class="tag-decoration">testing-v9.4</div><div id="tag20826" onclick="CopyToClipboard('tag20826');return false;" class="tag-decoration">testing-v9.4.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/176bacabf57e0f239fdd01cd4b9ff5576fc22269" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/46550047076" target="_blank">2026-12-01 01:01:52</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="nzbhydra2" \
        -p 5076:5076 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="5076/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/nzbhydra2
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      nzbhydra2:
        container_name: nzbhydra2
        image: ghcr.io/hotio/nzbhydra2
        ports:
          - "5076:5076"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=5076/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
