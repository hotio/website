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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag10690" onclick="CopyToClipboard('tag10690');return false;" class="tag-decoration">release</div><div id="tag10235" onclick="CopyToClipboard('tag10235');return false;" class="tag-decoration">release-86cc50a</div><div id="tag3780" onclick="CopyToClipboard('tag3780');return false;" class="tag-decoration">release-2.19.2</div><div id="tag24706" onclick="CopyToClipboard('tag24706');return false;" class="tag-decoration">release-v2</div><div id="tag18273" onclick="CopyToClipboard('tag18273');return false;" class="tag-decoration">release-v2.19</div><div id="tag11568" onclick="CopyToClipboard('tag11568');return false;" class="tag-decoration">release-v2.19.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/tautulli/commit/86cc50aedbaa0f719c313408c226e7e743307f0d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/49424796997" target="_blank">2026-12-14 23:59:42</a></td></tr>
<tr><td><div id="tag12237" onclick="CopyToClipboard('tag12237');return false;" class="tag-decoration">testing</div><div id="tag21726" onclick="CopyToClipboard('tag21726');return false;" class="tag-decoration">testing-85b9188</div><div id="tag32576" onclick="CopyToClipboard('tag32576');return false;" class="tag-decoration">testing-2.19.2</div><div id="tag6504" onclick="CopyToClipboard('tag6504');return false;" class="tag-decoration">testing-v2</div><div id="tag2554" onclick="CopyToClipboard('tag2554');return false;" class="tag-decoration">testing-v2.19</div><div id="tag29697" onclick="CopyToClipboard('tag29697');return false;" class="tag-decoration">testing-v2.19.2</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/tautulli/commit/85b9188dbf7ea48af462088a21b9a7bb1a534765" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/49424786871" target="_blank">2026-12-14 23:59:38</a></td></tr>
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
