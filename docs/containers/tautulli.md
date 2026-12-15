---
hide:
  - toc
title: hotio/tautulli
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/tautulli){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/tautulli){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/tautulli/tautulli){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag20327" onclick="CopyToClipboard('tag20327');return false;" class="tag-decoration">release</div><div id="tag9029" onclick="CopyToClipboard('tag9029');return false;" class="tag-decoration">release-86cc50a</div><div id="tag9139" onclick="CopyToClipboard('tag9139');return false;" class="tag-decoration">release-2.19.2</div><div id="tag2199" onclick="CopyToClipboard('tag2199');return false;" class="tag-decoration">release-v2</div><div id="tag21685" onclick="CopyToClipboard('tag21685');return false;" class="tag-decoration">release-v2.19</div><div id="tag9716" onclick="CopyToClipboard('tag9716');return false;" class="tag-decoration">release-v2.19.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/tautulli/commit/86cc50aedbaa0f719c313408c226e7e743307f0d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/49424796997" target="_blank">2026-12-14 23:59:42</a></td></tr>
<tr><td><div id="tag29475" onclick="CopyToClipboard('tag29475');return false;" class="tag-decoration">testing</div><div id="tag1307" onclick="CopyToClipboard('tag1307');return false;" class="tag-decoration">testing-d96c28c</div><div id="tag131" onclick="CopyToClipboard('tag131');return false;" class="tag-decoration">testing-2.19.2</div><div id="tag2619" onclick="CopyToClipboard('tag2619');return false;" class="tag-decoration">testing-v2</div><div id="tag12295" onclick="CopyToClipboard('tag12295');return false;" class="tag-decoration">testing-v2.19</div><div id="tag16302" onclick="CopyToClipboard('tag16302');return false;" class="tag-decoration">testing-v2.19.2</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/tautulli/commit/d96c28c773eedd2968b0c3a3cde7d871785d836e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/48850665971" target="_blank">2026-12-11 18:44:43</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="tautulli" \
        -p 8181:8181 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="8181/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/tautulli
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      tautulli:
        container_name: tautulli
        image: ghcr.io/hotio/tautulli
        ports:
          - "8181:8181"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8181/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
